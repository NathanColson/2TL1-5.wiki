# CAHIER DES CHARGES

**Projet** : Système de gestion des réservations et des tables pour "La Bonne Fourchette"

**Client** : Chef Gaston Gourmet

**Groupe** : Nathan Colson et Hugo Noppe (2TL1-5)

**Date** : 01/11/2024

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


## 6. Plan des Tables et Positionnement dans l'Espace Physique

Pour gérer les tables de manière optimale et permettre au logiciel de visualiser leur emplacement dans le restaurant, voici une approche détaillée :

1. Identification et Capacité des Tables
   - Numéros et capacités fixes : Chaque table a un numéro unique et une capacité fixe, facilitant la gestion et l’assignation des réservations :
      - Par exemple : Table 1 (4 personnes), Table 2 (2 personnes), Table 3 (6 personnes).
   - Gestion des groupes : Pour les grandes réservations, le système fusionne automatiquement les tables adjacentes (par exemple, Table 1 et Table 2 pour un groupe de 6 personnes), en les marquant comme une seule unité pour éviter la double réservation.

2. Plan de Salle Numérique
   - Plan visuel : Le logiciel intègre une représentation visuelle de la salle du restaurant, correspondant à l’agencement physique avec des icônes pour chaque table.
   - Coordonnées de positionnement : Chaque table est placée sur le plan avec des coordonnées spécifiques (ex. : Table 1 à (100, 150)). En cas de réorganisation, les tables peuvent être déplacées directement sur le plan.

3. Suivi en Temps Réel
   - Codes couleur : Le plan de salle affiche l’état de chaque table en temps réel (libre, réservée, occupée, en nettoyage) pour une vue d’ensemble rapide.
   - Option de suivi avancé (si nécessaire) : Des capteurs RFID ou Bluetooth peuvent être intégrés pour détecter automatiquement tout déplacement des tables et mettre à jour le plan en conséquence.

4. Vue par Rôle
   - Responsable de salle : Accès complet pour gérer l’agencement, les réservations et les fusions de tables.
   - Personnel en salle : Vue simplifiée du plan pour consulter l’état des tables, les réservations, et les commandes en attente.

Cette configuration améliore la fluidité des opérations et permet une gestion de l’espace efficace, tout en restant adaptable aux besoins futurs du restaurant.


## 7. Demandes fonctionnelles

Les demandes fonctionnelles correspondent aux fonctionnalités principales que le logiciel doit fournir pour répondre aux besoins opérationnels du restaurant :

1. Prise de Réservations

   Formulaire de réservation permettant de saisir les informations essentielles :
   - Nom du client.
   - Numéro de téléphone.
   - Date et heure de la réservation.
   - Nombre de personnes.

   Attribution automatique des tables : le logiciel doit suggérer une table en fonction de la capacité et de la disponibilité, en évitant les doubles réservations.

   Gestion des modifications et annulations de réservations :
   - Possibilité de modifier les informations d’une réservation (changement de date, heure, nombre de personnes, etc.).
   - Annulation simple d’une réservation en conservant un historique pour référence future.

   Capacité d'ajouter ou de retirer des tables : le personnel doit pouvoir adapter la liste des tables disponibles en fonction des besoins du restaurant ou des événements spéciaux.

2. Gestion des Tables

   Visualisation en temps réel de l’état de chaque table (libre, réservée, occupée, ou en nettoyage), pour une gestion claire de l’occupation.

   Représentation graphique du plan de salle :
   - Visualisation des tables avec un emplacement correspondant à la disposition réelle de la salle.
   - Chaque table est définie par un numéro unique, sa capacité, et ses coordonnées sur le plan.

   Fusion des tables : possibilité de fusionner des tables adjacentes pour les groupes. Cette fusion doit être facilement activable dans l'interface et afficher la nouvelle capacité totale.

   Ajout/suppression de tables sur le plan visuel en cas de réaménagement ou d’événements.

3. Prise de Commandes et Suivi

   Saisie des commandes : chaque commande doit être liée à une table spécifique. Le personnel de salle doit pouvoir sélectionner la table, saisir les plats commandés, et transmettre la commande en cuisine.

   Suivi de l’état des commandes :
   - Statuts de commande : en préparation, prête, servie.
   - Notifications automatiques au personnel de salle dès qu’une commande est prête, afin d’optimiser le service.

   Consultation de l’historique de commandes par table, permettant au personnel de revoir les commandes si nécessaire.

4. Plan de Salle Visuel

   Affichage d’un plan de salle conforme au plan physique du restaurant :
   - Vue d’ensemble de l’état des tables en temps réel.
   - Visualisation rapide des tables libres, réservées, et occupées pour optimiser le placement des clients.

   Mise à jour du plan de salle : le système doit permettre de réaménager facilement le plan en cas de changement de configuration.

5. Tableau de Bord et Statistiques

   Indicateurs clés de performance pour aider la gestion :
   - Taux d’occupation des tables : pourcentage de tables occupées sur une période donnée.
   - Nombre de clients servis (par jour, semaine, mois).
   - Identification des heures de pointe.
   - Taux d’annulation des réservations.
   - Temps moyen d’occupation d’une table.

   Filtrage des données : capacité à afficher les données par jour, semaine, créneau horaire, etc., pour une analyse précise.

## 8. Demandes non fonctionnelles

Les demandes non fonctionnelles définissent les exigences de qualité, de performance, et de sécurité :

1. Simplicité et Réactivité

   Interface utilisateur intuitive : le logiciel doit être simple à utiliser même pour des utilisateurs peu familiers avec la technologie. Les actions courantes (prise de réservation, visualisation des tables, etc.) doivent être réalisables en quelques clics.

   Temps de réponse rapide : le logiciel doit être réactif pour ne pas ralentir le service, surtout pendant les heures de pointe.

2. Fonctionnement en Mode Local

   Autonomie hors connexion : le logiciel doit fonctionner sans connexion Internet, avec toutes les données stockées en local pour éviter les interruptions dues à des problèmes de réseau.

   Sauvegarde automatique des données : sauvegarde régulière des informations de réservation, d'occupation, et de commandes pour minimiser les risques de perte de données.

3. Sécurité des Données

   Protection par mot de passe : l’accès à certaines fonctionnalités sensibles, comme la suppression de données ou l’accès aux statistiques, doit être restreint par un mot de passe pour prévenir toute manipulation non autorisée.

   Gestion des droits utilisateurs : capacité de créer des comptes avec différents niveaux d’accès (par exemple, un accès limité pour le personnel de salle et un accès complet pour le gestionnaire).

4. Évolutivité

   Conception modulaire : le logiciel doit être conçu pour permettre l’ajout futur de nouvelles fonctionnalités, comme des analyses statistiques avancées, ou des intégrations avec des systèmes de fidélisation ou de marketing.

5. Compatibilité Matérielle

   Logiciel léger : le programme doit pouvoir fonctionner efficacement sur un ordinateur de gamme moyenne sans nécessiter une puissance de calcul élevée.


##  9. Contraintes Techniques

- Système local sans serveur distant : Le système fonctionnera exclusivement sur un
ordinateur local sans connexion Internet.
- Stockage des données : Les données (réservations, commandes) seront stockées
localement sur l’ordinateur.
- Technologies : Utilisation de Python avec une interface graphique (Tkinter ou PyQt).


##  10. Planification du Projet

Phases du projet et moments clés de suivi client
### Phase 1 : Développement du Minimum Produit Viable (MPV) - Durée : 3 mois

Semaine 1 - Réunion de lancement :

- Validation des fonctionnalités essentielles et de l’interface.
- Définition des besoins spécifiques avec prise en compte des détails de navigation et ergonomie.

Fin du 1er mois - Premier retour client :

- Présentation d’une version initiale avec les éléments de base de la gestion des réservations.
- Recueil des premiers retours pour affiner l’interface utilisateur et la logique de navigation.

Fin du 2e mois - Deuxième retour client :

- Démonstration d’une gestion avancée des réservations et de la visualisation des tables.
- Test du module de prise de commande, vérification de la fluidité et des performances.
- Ajustements basés sur les retours de l’équipe pour garantir l’intuitivité.

Fin du 3e mois - Retour final pour le MPV :

- Livraison d’une version fonctionnelle du MPV pour tests en conditions réelles.
- Prise des retours d’utilisation pour préparer la Phase 2.

### Phase 2 : Tests, Optimisation et Fonctionnalités Avancées - Durée : 2 mois

Milieu du 4e mois - Retour client intermédiaire :

Présentation des améliorations intégrées (sécurité, sauvegarde locale, fusion de tables).
Test des fonctionnalités nouvelles ou ajustées selon l’évolution des besoins.

Fin du 5e mois - Retour final et validation du projet :

- Validation finale et formation rapide de l’équipe pour prise en main du système.
- Installation définitive en cuisine et vérification des sauvegardes et de la sécurité.
- Suivi post-lancement

Suivi mensuel pendant les 3 premiers mois d’utilisation :

- Contrôle de la performance et ajustement aux évolutions éventuelles des besoins du restaurant.



##  11. Minimum Viable Product (MVP)

Le MVP du système de gestion pour La Bonne Fourchette inclut les fonctionnalités essentielles suivantes :

- Prise de réservation : Interface simple pour entrer/modifier/annuler les réservations avec les informations de base (nom, téléphone, date, heure, nombre de personnes).
- Gestion des tables : Visuel en temps réel montrant les tables libres, réservées, ou occupées.
Prise de commande liée aux tables : Enregistrement des commandes par table et suivi de leur statut (en préparation, prête, servie).
- Plan de salle basique : Affichage des tables avec indication des réservations.
Sauvegarde locale automatique : Protection des données sans dépendance à Internet.

Ce MVP permettra une gestion plus fluide des réservations et des tables tout en garantissant un fonctionnement fiable du restaurant.


 ## 12. Budget

Le budget total est de 28 000 €, réparti comme suit :
- Développement (interface et back-end) : 20 000 €
- Tests et optimisation : 5 000 €
- Formation et installation : 3 000 €

Une maintenance régulière sera assurée pour corriger les bugs et mettre en place des
sauvegardes manuelles. 

Le coût mensuel estimé pour la maintenance est entre 100 et 500 € en fonction du travail à fournir.
