# C Multithreaded File Server

Étude de cas — serveur TCP concurrent de traitement de fichiers en C sous Linux.

## Objectif

Concevoir un serveur capable de traiter des requêtes de plusieurs clients, avec un ensemble de threads de travail et une coordination des accès concurrents.

## Compétences

- Architecture client-serveur et sockets TCP.
- Multiplexage des connexions et entrées-sorties non bloquantes.
- Threads POSIX, mutex et variables de condition.
- File de tâches et modèle producteur-consommateur.
- Synchronisation des lectures et écritures.
- Gestion des limites, déconnexions et arrêt propre.
- Tests unitaires et tests d'intégration réseau.

## Contribution personnelle

Projet universitaire réalisé en équipe. Mes contributions documentées correspondent aux lots B, C et E du projet ainsi qu'à l'analyse des questions techniques. Les fonctionnalités et résultats d'intégration décrits ici concernent la réalisation collective.

## Validation

Recompilation avec GCC, options `-Wall -Wextra -pthread`. Les tests unitaires de la file et des opérations sur les fichiers ont réussi. Les 8 groupes de tests d'intégration réseau ont également réussi, couvrant notamment la concurrence, la saturation, les déconnexions et l'arrêt du serveur.

Ces résultats concernent les scénarios de test du projet universitaire ; ils ne constituent pas une garantie de performance ou de sécurité en production.

## Technologies

C · Linux · GCC · Make · POSIX Threads · TCP/IP · Python (validation)

## English summary

Academic team project implementing a concurrent TCP file-processing server. The complete application was rebuilt and successfully passed eight network integration test groups, as well as the executed unit tests.

Le code source et les consignes évaluées ne sont pas publiés dans l'attente des autorisations nécessaires.

[Retour au portfolio](https://github.com/ArnoldKamgaing)
