# 3 — Premier workflow : planning quotidien

Importe `workflows/01-planning-demo.json`.

## Ce qu’il fait

1. **Manual Trigger** permet un lancement sans horaire.
2. **Configuration** contient les quatre chaînes.
3. **Créer les sujets** transforme la liste en quatre éléments.
4. **Préparer les brouillons** crée un titre, un statut et un chemin de travail.

Clique **Execute workflow**. Le dernier nœud doit retourner quatre éléments.

## Remplacer le lancement manuel

Ajoute un **Schedule Trigger** :

- Trigger interval : Days ;
- Trigger at hour : 06 ;
- Trigger at minute : 00 ;
- timezone du workflow : Europe/Paris.

Relie-le à **Configuration**. Pendant les tests, garde également le déclencheur manuel.

## Pourquoi un élément par vidéo ?

n8n pourra traiter chaque vidéo indépendamment. Un échec sur la chaîne jeunesse ne doit pas effacer les trois autres résultats. Ajoute plus tard **Loop Over Items** avec une concurrence faible pour limiter les coûts et les quotas.
