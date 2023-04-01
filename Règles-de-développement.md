# Règles pour les commits, les PR et les merge

## Les commits

Les commits doivent respecter les règles suivantes :

- Le préfixe doit être soit `[ADD]`, `[DEL]` ou `[FIX]`, suivi d'une description concise en anglais du changement effectué. Par exemple : `[ADD] login system now working with JWT token`.

## Les pull requests (PR)

Les pull requests doivent respecter les règles suivantes :

- Les PR doivent être ouvertes depuis une branche de fonctionnalité, avec un nom de branche qui décrit clairement la fonctionnalité ajoutée ou modifiée.
- Les PR doivent inclure une description claire des changements effectués, ainsi que des captures d'écran ou des liens vers des issues si nécessaire.
- Les PR doivent passer les tests unitaires avant d'être fusionnées dans la branche principale.

## Les merge

Les merge doivent respecter les règles suivantes :

- Les branches main sont protégées et doivent passer les tests unitaires pour pouvoir être transférées sur la branche de release.
- Les merge doivent être effectuées depuis une PR approuvée par au moins un autre développeur.
- Les messages de commit du merge doivent être clairs et concis, et doivent inclure une référence à la PR concernée. Par exemple : `Merge pull request #1234 - Ajout de la fonction de login`.

## Les issues

Les issues sont des tâches à réaliser pour améliorer le projet. Les issues doivent respecter les règles suivantes :

- Les issues doivent être créées pour chaque nouvelle fonctionnalité ou chaque bug identifié.
- Les issues doivent inclure une description claire des tâches à réaliser, ainsi que des captures d'écran ou des liens vers des PR si nécessaire.
- Les issues doivent être assignées à un développeur pour assurer le suivi du projet.
