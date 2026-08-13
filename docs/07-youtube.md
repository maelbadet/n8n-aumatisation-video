# 7 — Publication YouTube

## Préparation Google

1. crée un projet Google Cloud ;
2. active **YouTube Data API v3** ;
3. configure l’écran de consentement OAuth ;
4. crée un client OAuth Web ;
5. ajoute l’URL de redirection fournie par le credential n8n ;
6. dans n8n, crée un credential OAuth2 par chaîne ;
7. autorise la chaîne YouTube correcte.

Une autorisation OAuth correspond à la chaîne associée au compte choisi. Nomme les credentials clairement : `youtube-code-prod`, `youtube-kids-prod`, etc.

## Méthode prudente

Commence par publier en `private`, puis en `unlisted`. Ne programme `public` qu’après plusieurs tests.

Lors de `videos.insert`, renseigne notamment :

- titre, description, catégorie et langue ;
- `privacyStatus` ;
- `publishAt` si programmation ;
- `selfDeclaredMadeForKids=true` uniquement pour la chaîne jeunesse ;
- `containsSyntheticMedia=true` quand la règle YouTube l’exige.

## Important

Les contenus destinés aux enfants doivent être déclarés correctement. Ne cherche pas à contourner cette classification. Les appels API ont des quotas : ajoute des reprises limitées, jamais une boucle infinie.
