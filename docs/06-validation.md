# 6 — Validation humaine

La validation est une barrière de sécurité, pas une simple notification.

## États

`DRAFT → RENDERED → REVIEW_REQUIRED → APPROVED → SCHEDULED → PUBLISHED`

Un refus donne `REJECTED`, avec un motif.

## Version simple pour débuter

1. génère la vidéo ;
2. enregistre-la ;
3. envoie-toi un e-mail avec le titre et le chemin ;
4. ouvre n8n ;
5. modifie manuellement `approved=true` dans un workflow de publication séparé.

## Version avec webhook

Crée deux URL impossibles à deviner : approuver et refuser. Stocke en base :

- `jobId` ;
- un jeton à usage unique ;
- expiration ;
- décision ;
- date ;
- empreinte du fichier.

Le webhook vérifie le jeton, l’expiration et que le job est encore `REVIEW_REQUIRED`. Il ne doit pas accepter un simple `?approved=true` public.

## Liste de contrôle

- vidéo originale ;
- texte et voix corrects ;
- faits vérifiés ;
- absence de contenu protégé ;
- étiquette IA nécessaire ;
- réglage jeunesse correct ;
- titre non trompeur ;
- aucune donnée privée ;
- son autorisé ;
- fichier final regardé entièrement.
