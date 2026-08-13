# Automatisation vidéo multi-chaînes avec n8n

Ce dépôt explique, pas à pas, comment construire une chaîne de production de **4 vidéos originales par jour** sans publier accidentellement du contenu non vérifié.

## Chaînes prévues

| Code | Chaîne | Sujet | Destination |
|---|---|---|---|
| `code` | Code en 30 secondes | programmation, DevOps, cybersécurité | YouTube Shorts + TikTok |
| `kids` | La Boîte à Pourquoi | apprentissage ludique | YouTube, marqué « destiné aux enfants » |
| `absurde` | Bestiaire Bizarre | fiction IA absurde | YouTube Shorts + TikTok |
| `future` | Et si demain… | science, technologie, scénarios | YouTube Shorts + TikTok |

## Principe important

n8n orchestre les étapes. Il ne remplace pas :

- un modèle de texte pour les scripts ;
- un moteur d’images ou de vidéos ;
- un outil de synthèse vocale ;
- FFmpeg pour assembler le MP4 ;
- les API officielles YouTube et TikTok ;
- la validation humaine.

## Parcours conseillé

1. [Installer n8n](docs/01-installation.md)
2. [Comprendre l’interface](docs/02-debuter-n8n.md)
3. [Importer le premier workflow](docs/03-premier-workflow.md)
4. [Configurer les quatre chaînes](docs/04-chaines-et-prompts.md)
5. [Générer une vidéo](docs/05-production-video.md)
6. [Ajouter la validation humaine](docs/06-validation.md)
7. [Publier sur YouTube](docs/07-youtube.md)
8. [Préparer TikTok](docs/08-tiktok.md)
9. [Sécuriser et superviser](docs/09-securite-exploitation.md)

## Workflows fournis

- `workflows/01-planning-demo.json` : fonctionne sans clé API et prépare quatre sujets.
- `workflows/02-error-handler.json` : modèle de gestion centralisée des erreurs.
- `workflows/03-production-skeleton.json` : architecture complète, sans appels payants ni publication.

Import : **n8n → Workflows → Import from File**. Laisse chaque workflow sur **Inactive** pendant les essais.

## État de publication

Cette version ne publie rien. Elle produit uniquement des données de démonstration et des fichiers de préparation. Les identifiants ne doivent jamais être ajoutés à GitHub.
