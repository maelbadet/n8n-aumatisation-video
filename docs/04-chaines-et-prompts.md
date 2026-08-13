# 4 — Configuration des chaînes et prompts

Ne place pas quatre sujets dans le même prompt. Chaque chaîne possède son identité et ses règles.

## Structure recommandée

```json
{
  "id": "code",
  "name": "Code en 30 secondes",
  "audience": "adultes et débutants en informatique",
  "madeForKids": false,
  "durationSeconds": 30,
  "destinations": ["youtube", "tiktok"]
}
```

## Règles communes du générateur de script

Demande une sortie JSON stricte :

```json
{
  "title": "60 caractères maximum",
  "hook": "phrase d’ouverture",
  "scenes": [
    {"duration": 5, "voice": "texte prononcé", "visual": "description originale"}
  ],
  "description": "description courte",
  "tags": ["tag1", "tag2"],
  "riskFlags": []
}
```

Contrôles obligatoires :

- durée totale conforme ;
- aucun fait non vérifié présenté comme certain ;
- aucune personnalité, marque ou œuvre copiée ;
- pas de voix ou visage imitant une personne réelle ;
- contenu jeunesse calme, éducatif et adapté ;
- aucune instruction cyber offensive exploitable ;
- pas de répétition avec les sujets récents.

## Stocker les prompts

Commence avec un nœud **Edit Fields**. Ensuite, place les versions dans un fichier ou une base. Versionne les prompts, mais jamais les clés d’API.
