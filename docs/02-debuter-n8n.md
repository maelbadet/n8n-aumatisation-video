# 2 — Comprendre n8n

Un **workflow** est un graphe de nœuds. Chaque nœud reçoit une liste d’éléments JSON, effectue une action puis transmet le résultat.

## Les nœuds utilisés

- **Schedule Trigger** : démarre à une heure donnée.
- **Manual Trigger** : démarre avec « Execute workflow ».
- **Edit Fields (Set)** : crée ou modifie des champs.
- **Code** : applique du JavaScript aux éléments.
- **IF / Switch** : choisit une branche.
- **HTTP Request** : appelle une API.
- **Execute Command** : lance FFmpeg. À réserver à un n8n auto-hébergé.
- **Read/Write Files from Disk** : manipule les médias.
- **Wait** : suspend le traitement jusqu’à une validation.
- **Error Trigger** : reçoit l’échec d’un autre workflow.

## Données et expressions

`$json` désigne l’élément courant.

```text
{{$json.channel.name}}
{{$json.script.title}}
{{$now.toISO()}}
```

Pour lire un nœud nommé « Configuration » :

```text
{{ $('Configuration').item.json.outputDirectory }}
```

## Tester correctement

1. importe le workflow ;
2. laisse-le inactif ;
3. exécute nœud par nœud ;
4. inspecte l’onglet **Output** ;
5. épingle uniquement de fausses données ;
6. retire les données épinglées avant activation ;
7. teste une vidéo privée ou non répertoriée avant toute publication.
