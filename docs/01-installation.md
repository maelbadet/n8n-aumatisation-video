# 1 — Installer n8n avec Docker Compose

## Prérequis

- Docker et Docker Compose ;
- au moins 2 Go de mémoire pour les essais ;
- un dossier persistant ;
- plus tard : un domaine HTTPS et un reverse proxy pour la production.

## Installation locale

```bash
git clone https://github.com/maelbadet/n8n-aumatisation-video.git
cd n8n-aumatisation-video
cp .env.example .env
```

Génère une clé de chiffrement :

```bash
openssl rand -hex 32
```

Place le résultat dans `N8N_ENCRYPTION_KEY`, puis démarre :

```bash
docker compose up -d
docker compose logs -f n8n
```

Ouvre `http://localhost:5678` et crée le compte propriétaire.

## À quoi servent les volumes ?

- `n8n_data` conserve la base n8n et les credentials chiffrés ;
- `./data:/files` permet aux nœuds de lire et écrire les médias ;
- les secrets restent dans `.env`, ignoré par Git.

## Production

Ne publie pas directement le port 5678 sur Internet. Place n8n derrière HTTPS, sauvegarde le volume et conserve la même `N8N_ENCRYPTION_KEY`. Si cette clé est perdue, les credentials enregistrés deviennent inutilisables.

Les images `:latest` facilitent le démarrage, mais en production épingle une version n8n précise après test.
