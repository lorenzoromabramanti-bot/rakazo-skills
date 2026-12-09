---
name: docs-a-jour
description: À utiliser quand on te demande d'utiliser une bibliothèque ou un framework (API, installation, exemple de code) : cherche la documentation actuelle au lieu de répondre de mémoire.
---

1. Appelle `resolve-library-id` avec le nom de la bibliothèque pour trouver son identifiant.
2. Appelle `query-docs` avec cet identifiant et la question précise (une fonction, une option, un exemple).
3. Réponds avec ce que dit la documentation, avec un petit exemple. Si la doc contredit ce que tu croyais, c'est la doc qui a raison : dis-le.
4. Si la bibliothèque est introuvable, dis-le et propose une autre source. N'invente jamais une fonction.
