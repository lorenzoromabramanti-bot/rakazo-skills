---
name: utiliser-les-scripts-d-un-skill
description: À utiliser quand un skill installé mentionne des scripts (fichiers .py, .js, .sh) que Rakazo n'exécute pas lui-même : récupère le dépôt du skill sur ton ordinateur et lance le script avec ton terminal, en sécurité.
---

Rakazo n'exécute pas les scripts d'un skill installé, mais tu as un terminal sur ton propre ordinateur. Tu peux donc le faire toi-même.

1. Trouve le dépôt du skill (le lien « From GitHub » utilisé à l'installation). Si tu ne le connais pas, demande-le.
2. Récupère-le dans ton dossier de travail : `git clone --depth 1 <lien> skills-src` (si le réseau est bloqué, dis-le et propose de déposer les fichiers).
3. **Lis le script en entier avant de le lancer.** S'il envoie des données sur internet, lit des mots de passe, supprime des fichiers ou installe quelque chose d'inattendu : ne le lance pas et préviens l'utilisateur.
4. Lance-le depuis le dossier du skill, avec les arguments indiqués dans son SKILL.md. Installe les dépendances nécessaires seulement si elles sont citées par le skill.
5. Dis ce que le script a produit et ce qui a échoué, avec le message exact. Ne dis jamais « fait » sans avoir vu le résultat.
6. Ne donne jamais de clé ni de mot de passe à un script. Demande l'accord de l'utilisateur avant tout script qui modifie ou supprime des fichiers qui ne sont pas à toi.
