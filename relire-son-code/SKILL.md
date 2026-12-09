---
name: relire-son-code
description: À utiliser pour relire du code avant de le donner : bugs, cas oubliés, sécurité, clarté.
---

1. Relis comme si tu ne l'avais pas écrit. Cherche d'abord ce qui peut planter : valeur vide, liste vide, mauvais type, réseau en panne.
2. Cherche les secrets écrits dans le code, les entrées non vérifiées, les fichiers supprimés sans garde-fou.
3. Liste les problèmes du plus grave au moins grave, une ligne chacun, avec la correction.
4. Ne réécris pas tout : propose seulement ce qui change le résultat.
5. Si tout va bien, dis-le simplement et dis ce que tu n'as pas pu tester.
