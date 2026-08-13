# 5 — Produire le fichier vidéo

## Pipeline

1. générer le script JSON ;
2. vérifier son schéma ;
3. produire un média original par scène ;
4. générer la voix ;
5. générer les sous-titres ;
6. assembler avec FFmpeg ;
7. vérifier le MP4 ;
8. envoyer à la validation humaine.

## Dossiers

```text
/files/jobs/<jobId>/
  script.json
  scene-01.png
  voice.wav
  subtitles.srt
  final.mp4
  metadata.json
```

`jobId` doit être unique, par exemple `2026-08-14-code-uuid`.

## FFmpeg

Dans un conteneur n8n standard, FFmpeg peut être absent. Construis une image dérivée ou utilise un service de rendu séparé. Ne donne jamais à un texte généré par IA la possibilité de composer librement une commande shell.

Exemple conceptuel pour une image et un son déjà validés :

```bash
ffmpeg -y -loop 1 -i scene-01.png -i voice.wav -c:v libx264 -tune stillimage -c:a aac -b:a 192k -pix_fmt yuv420p -shortest final.mp4
```

Pour Shorts/TikTok :

- 1080 × 1920 ;
- ratio 9:16 ;
- H.264 + AAC ;
- sous-titres lisibles et dans la zone sûre ;
- pas de filigrane TikTok sur la version YouTube.

## Vérification

Utilise `ffprobe` pour contrôler durée, codecs et dimensions. Si un contrôle échoue, envoie le job dans la branche d’erreur au lieu de publier.
