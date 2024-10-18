# CAHIER DES CHARGES

**Projet** : Système de gestion des réservations et des tables pour "La Bonne Fourchette"

**Client** : Chef Gaston Gourmet

**Groupe** : Nathan Colson et Hugo Noppe (2TL1-5)

**Date** : 18/10/2024

**Lien vers le chatbot** : https://chatgpt.com/share/67121dac-cd2c-8011-a1e3-c516508f09b0



## 1. Présentation du Client 

Chef Gaston Gourmet, créateur passionné de *La Bonne Fourchette*, un restaurant étoilé Michelin, allie tradition et créativité de la haute cuisine française pour offrir une expérience culinaire inoubliable. 

Chaque détail, de l'assiette au service, est soigneusement supervisé. Le restaurant accueille des dîners romantiques, des repas d'affaires et des réunions familiales. 


## 2. Présentation du Projet

Chef Gaston Gourmet, à la tête du restaurant étoilé "La Bonne Fourchette", souhaite
simplifier et automatiser la gestion quotidienne des réservations, des tables et des
commandes de son restaurant.

L’objectif est de mettre en place un système local ne nécessitant pas de connexion Internet,
facile à utiliser par le personnel sur un ordinateur unique situé au restaurant.

En mettant en place un logiciel qui permet de :

- Une gestion simple des réservations (prise, modification, annulation).
- Un suivi en temps réel des tables, indiquant celles qui sont libres ou occupées.
- La modification de la disposition des tables pour les grands groupes.
- La saisie et l'envoi des commandes en cuisine, avec suivi de l'avancement.
- Un plan visuel de la salle pour optimiser la gestion des tables.
- L'accès à des statistiques sur les réservations, l'occupation et les commandes.



## 3. Parties Prenantes

Les personnes impliquées dans la création du logiciel :

- Client : Chef Gaston Gourmet, responsable du restaurant "La Bonne Fourchette".
- Prestataire : Nathan Colson et Hugo Noppe (groupe : 2LT1-5).
- Utilisateurs finaux : Le personnel de salle, les hôtes et hôtesses en charge des réservations.


## 4. Objectif du Projet

Le but du projet est de développer une solution de gestion des réservations, des tables et
des commandes qui soit locale, intuitive et efficace, permettant au personnel du restaurant
de gérer ces tâches facilement sans dépendre d'une connexion internet ou d'une
infrastructure externe. 

Cette solution doit contribuer à l'optimisation de l’espace, à la
fluidité du service et à une meilleure gestion des flux de clients.


## 5. Profils des Utilisateurs

Le système sera utilisé par :
- Le personnel d’accueil : Pour gérer les réservations et l’occupation des tables.
- Les serveurs et le personnel de salle : Pour suivre et enregistrer les commandes, ainsi que
l’état des tables (occupées, libres, en nettoyage).

Ces utilisateurs feront des retours au client sur la simplicité d'utilisation du logiciel et sur les améliorations à apporter.

## 6. Demandes fonctionnelles

Les fonctionnalités attendues du système de gestion des réservations de *La Bonne Fourchette* sont :

- Gestion des réservations : prendre, modifier et annuler des réservations avec les informations clients (nom, téléphone, date, heure, nombre de personnes).
- Gestion des tables : suivre en temps réel la disponibilité des tables (libres, réservées, occupées) et fusionner des tables pour les grands groupes.
- Gestion des commandes : prendre des commandes, suivre leur statut (préparation, prête, servie) et consulter l'historique.
- Plan de salle visuel : affichage interactif des tables libres ou réservées en temps réel.
- Tableau de bord : statistiques sur les réservations, les commandes et le taux d'occupation des tables.
- Sauvegarde locale : enregistrement des données localement sans besoin d'Internet.
- Interface simple : navigation intuitive et réponse rapide.
- Sécurité : sauvegarde automatique et protection par mot de passe pour les fonctions administratives.
- Ergonomie : Interface simple et intuitive, avec des temps de réponse rapides, optimisée
pour un écran de PC standard.
- Technologie : Application développée en Python avec des sauvegardes locales sous forme
de fichiers CSV ou dans une base de données SQLite.


##  7. Contraintes Techniques

- Système local sans serveur distant : Le système fonctionnera exclusivement sur un
ordinateur local sans connexion Internet.
- Stockage des données : Les données (réservations, commandes) seront stockées
localement sur l’ordinateur.
- Technologies : Utilisation de Python avec une interface graphique (Tkinter ou PyQt).


##  8. Gestion du Projet

Le projet sera divisé en deux phases :
- Phase 1 (3 mois) : Design, développement des fonctionnalités principales (réservations,
gestion des tables, prise de commandes). Le système devrait déjà être utilisable dans le restaurant.
- Phase 2 (2 mois) : Tests, optimisation de l’interface, ajout du tableau de bord et des
statistiques. Des améliorations seront aussi à faire en fonction des retours de l'équipe du client. 


##  9. Minimum Viable Product (MVP)

Le MVP du système de gestion pour La Bonne Fourchette inclut les fonctionnalités essentielles suivantes :

- Prise de réservation : Interface simple pour entrer/modifier/annuler les réservations avec les informations de base (nom, téléphone, date, heure, nombre de personnes).
- Gestion des tables : Visuel en temps réel montrant les tables libres, réservées, ou occupées.
Prise de commande liée aux tables : Enregistrement des commandes par table et suivi de leur statut (en préparation, prête, servie).
- Plan de salle basique : Affichage des tables avec indication des réservations.
Sauvegarde locale automatique : Protection des données sans dépendance à Internet.

Ce MVP permettra une gestion plus fluide des réservations et des tables tout en garantissant un fonctionnement fiable du restaurant.


 ## 10. Budget

Le budget total est de 28 000 €, réparti comme suit :
- Développement (interface et back-end) : 20 000 €
- Tests et optimisation : 5 000 €
- Formation et installation : 3 000 €


##  11. Maintenance

Une maintenance régulière sera assurée pour corriger les bugs et mettre en place des
sauvegardes manuelles. 

Le coût mensuel estimé pour la maintenance est de 500 €.
