# 8 — Publication TikTok

TikTok nécessite une application développeur, OAuth et l’autorisation de chaque compte.

## Deux modes

- **Upload** : envoie un brouillon que tu termines dans TikTok ; recommandé au départ.
- **Direct Post** : publication directe avec le scope `video.publish`, après validation/audit de l’application.

Sans audit, une intégration Direct Post peut être limitée au privé. Chaque compte TikTok doit autoriser l’application et possède son propre jeton.

## Étapes n8n

1. demander les informations du créateur ;
2. vérifier la durée maximale et les options de confidentialité ;
3. initialiser l’upload ;
4. envoyer le binaire ou fournir une URL appartenant à un domaine vérifié ;
5. conserver le `publish_id` ;
6. suivre le statut par webhook ou interrogation limitée ;
7. enregistrer l’URL finale ou l’erreur.

Ne contourne pas l’API avec une automatisation de navigateur ou des cookies de session. Prévois une validation dans l’application TikTok tant que Direct Post n’est pas approuvé.
