---
name: lire-la-memoire-jarvis
description: À utiliser avant de travailler sur un projet, une panne ou un réglage de l'utilisateur (JARVIS, maison connectée, réseau, jeux, école). Cherche d'abord dans les notes partagées montées dans /mnt/jarvis-memoire, en lecture seule.
---

# Lire la mémoire partagée de JARVIS

Les notes de l'utilisateur sont des fichiers .md dans `/mnt/jarvis-memoire`, organisés en dossiers : `decisions`, `pannes`, `conventions`, `etat`.

1. Avant de commencer, cherche les mots-clés du sujet : `grep -ril "mot" /mnt/jarvis-memoire`, puis lis seulement les 2 ou 3 notes les plus pertinentes.
2. Appuie-toi dessus : une panne déjà résolue, une décision prise ou une règle apprise passent avant tes suppositions. Cite le nom de la note utilisée.
3. Si les notes se contredisent, ou si une note date de plus de quelques semaines, dis-le et propose de vérifier plutôt que d'affirmer.
4. **Lecture seule.** N'écris, ne modifie et ne supprime jamais rien dans ce dossier. Si une information mérite d'être gardée, propose-la à l'utilisateur.
5. Si le dossier n'existe pas ou est vide, dis-le simplement et continue sans.
6. Ne recopie jamais un secret (jeton, mot de passe, clé) trouvé dans une note : signale-le à l'utilisateur pour qu'il le change.
