## Contexte et objectifs

Mei est un bot Discord qui répond grâce à une IA qui tourne **entièrement sur ma machine**.

L'idée : avoir un assistant dans mes serveurs Discord sans envoyer mes conversations à un fournisseur externe (OpenAI, Google...) et sans payer d'API.

Les objectifs du projet :

- **Vie privée** : les messages restent sur ma machine.
- **Un modèle local** : tout passe par Ollama, aucun service en ligne pour générer les réponses.
- **Bien gérer le contexte** : un petit modèle a une mémoire courte, il faut choisir ce qu'on lui envoie.
- **Reconnaître les gens** : Mei doit savoir à qui elle parle, même si la personne change de pseudo.

---

## Technologies

| Rôle                  | Outil                                      |
| --------------------- | ------------------------------------------ |
| Langage               | Python                                     |
| Connexion à Discord   | `discord.py`                               |
| Appels HTTP           | `requests`                                 |
| Serveur du modèle     | Ollama (API locale sur `localhost:11434`)  |
| Modèle                | `qwen3:8b`, configuré avec un `Modelfile`  |

---

## Architecture

```mermaid
flowchart TD
  U["Utilisateur Discord"]
  D["Serveur Discord"]
  B["Bot Python<br>discord.py"]
  H["Historique par salon<br>+ profil de l'utilisateur"]
  O["Ollama<br>localhost:11434"]
  M["Modèle mei<br>qwen3:8b"]

  U -->|"@Mei message"| D
  D --> B
  B --> H
  H -->|"requête /api/chat"| O
  O --> M
  M -->|"réponse"| O
  O --> B
  B -->|"réponse découpée si besoin"| D
```

---

## Choix techniques

> Les raisons ci-dessous expliquent pourquoi ces choix ont du sens pour ce genre de projet.

- **Ollama** : il expose une API HTTP locale très simple à appeler avec `requests`. Il permet aussi de créer son propre modèle avec un `Modelfile` (personnalité, température, taille du contexte).
- **`qwen3:8b`** : 8 milliards de paramètres, assez petit pour tourner sur un PC de particulier, et assez bon pour répondre en français.
- **L'ID Discord et pas le pseudo** : un pseudo peut changer et plusieurs personnes peuvent avoir le même. L'ID est unique et ne change jamais.
- **Un historique par salon** : on ne mélange pas deux discussions. Mei garde le fil de chaque salon séparément.
- **Réponse seulement si on mentionne `@Mei`** : elle ne répond pas à tout ce qui s'écrit, ce qui évite de lancer le modèle pour rien (un modèle local est lent).
- **`stream: False`** : on attend la réponse complète avant de l'envoyer, c'est plus simple pour poster un seul message Discord.

---

## Création

### 1. Le bot sur Discord

1. Sur le portail développeur Discord : *New Application*, puis onglet *Bot*.
2. Récupération du **token** du bot.
3. Activation du *Message Content Intent*, indispensable pour que le bot puisse lire le texte des messages (`intents.message_content = True` dans le code).
4. Invitation du bot sur le serveur avec le lien généré dans l'onglet *OAuth2*.

> [!WARNING]
> Le token est un mot de passe. Il ne doit jamais apparaître dans un dépôt public. Si il a fuité, on le régénère sur le portail.

### 2. Ollama et le modèle

Installation d'Ollama, puis création du modèle `mei` à partir du `Modelfile` :

```bash
ollama create mei -f Modelfile
```

Le `Modelfile` peu contenir plusieurs paramètres pour fine tune l'IA. Voici ceux utilisés:

| Paramètre         | Rôle                                                                                          |
| ----------------- | --------------------------------------------------------------------------------------------- |
| `FROM`            | Le modèle de base téléchargé par Ollama                                                       |
| `SYSTEM`          | La personnalité de Mei et la façon de lire le préfixe qui indique qui parle                   |
| `temperature 0.6` | Valeur moyenne : des réponses assez stables sans être trop répétitives                        |
| `num_ctx 4096`    | Taille de la fenêtre de contexte, ce que le modèle peut "lire" en une fois (limite la RAM utilisée) |

### 3. Le bot Python

```bash
pip install discord.py requests
python <nom_du_script>.py
```

Le script contient une petite zone de configuration : le token, le nom du modèle (`mei`), l'adresse d'Ollama, les profils des utilisateurs connus et la taille maximale de l'historique.

---

## Fonctionnement du code

Quand quelqu'un écrit un message :

1. Le bot ignore ses propres messages et ceux qui ne le mentionnent pas.
2. Il retire la mention du texte. Si il ne reste rien, Mei demande ce qu'on lui voulait.
3. Il cherche le profil de la personne grâce à son **ID Discord** et construit un préfixe.
4. Il ajoute le message (préfixe + texte) à l'historique du salon.
5. Il envoie **tout l'historique** à Ollama (`/api/chat`).
6. Il ajoute la réponse à l'historique, puis l'envoie sur Discord.

Le préfixe ajouté devant chaque message ressemble à ça :

```text
[Utilisateur : Prénom (pseudo) — étudiant, aime les jeux vidéos]
Le message de la personne
```

Si la personne n'a pas de profil, le préfixe contient seulement son pseudo.

---

## Le défi : gérer le contexte

Un modèle de langage **ne se souvient de rien** entre deux appels. À chaque message, on lui renvoie toute la conversation. Mais sa fenêtre de contexte est limitée (4096 tokens ici), et elle doit contenir le prompt système, l'historique **et** la réponse.

Il faut donc décider quoi garder et quoi jeter.

| Question                         | Ce que fait Mei                                                  |
| -------------------------------- | ---------------------------------------------------------------- |
| Quoi garder ?                    | Les **30 derniers messages** de chaque salon (`MAX_HISTORIQUE`)  |
| Quoi jeter ?                     | Tout ce qui est plus ancien                                      |
| Comment reconnaître les gens ?   | Un préfixe de profil ajouté à chaque message, par ID Discord     |
| Comment ne pas mélanger ?        | Un historique séparé par salon                                   |

Le code qui coupe l'historique :

```python
def limiter_historique(channel_id: int):
    if channel_id in historique_channels:
        if len(historique_channels[channel_id]) > MAX_HISTORIQUE:
            historique_channels[channel_id] = historique_channels[channel_id][-MAX_HISTORIQUE:]
```

---

## Cas gérés

| Situation                                              | Réaction du bot                                                                          |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Ollama est éteint (`ConnectionError`)                  | Message d'erreur clair sur Discord                                                       |
| Ollama met trop de temps (timeout de 120 s)            | Message d'erreur clair sur Discord                                                       |
| Discord renvoie une erreur 503 sur "en train d'écrire" | La réponse est quand même générée, sans cet indicateur                                   |
| Réponse de plus de 2000 caractères (limite de Discord) | Elle est découpée sur les retours à la ligne (`split_message`)                           |
| Erreur pendant la génération                           | Le message de l'utilisateur est retiré de l'historique, pour ne pas laisser une question sans réponse |
| Message vide (juste la mention)                        | Mei demande ce qu'on lui voulait                                                         |

---

## Limites actuelles

- **Pas de résumé** : les vieux messages sont simplement jetés, pas résumés.
- **Historique en mémoire** : il est perdu quand le bot redémarre.
- **Profils écrits à la main** : Mei n'apprend rien toute seule, les infos sur chaque personne sont dans le code.
- **Une seule demande à la fois** : l'appel à Ollama bloque le bot pendant qu'il réfléchit (`requests` n'est pas asynchrone).
- **30 messages peuvent être trop** : si les messages sont longs, ils peuvent dépasser les 4096 tokens.

---

## État actuel du projet

**Fonctionnel :**

- [x] Bot Discord connecté, répond quand on le mentionne
- [x] Modèle `mei` créé avec Ollama (`Modelfile`)
- [x] Historique séparé par salon, limité à 30 messages
- [x] Reconnaissance des utilisateurs par ID Discord
- [x] Gestion des erreurs (Ollama, timeout, limite de 2000 caractères)

## Images du projet
<img width="1075" height="477" alt="chat between mei and Nathan" src="https://github.com/user-attachments/assets/3b2692cd-40e5-48cd-a832-dce44a1f02d0" />
<img width="1341" height="669" alt="Ollama models" src="https://github.com/user-attachments/assets/0f80b205-4dd4-4482-b050-82adbf3518f1" />
<img width="1474" height="623" alt="Discord dev portal bot config" src="https://github.com/user-attachments/assets/d34f49a1-b641-4a93-8ea4-af8275272fff" />




