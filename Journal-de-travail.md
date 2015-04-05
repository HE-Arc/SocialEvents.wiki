# Journal de travail de l'équipe

## Statistiques

Le quota d'heures a été atteint et dépassé, comme l'atteste les informations de travail ci-dessous (_la preuve de ce fait est laissée au lecteur_).

## 2015-02-09

* Conception de la base de données
* Définition des fonctionnalités
* Mise en place GitHub et projet Rails
* Recherches sur Gems pour authentification Facebook et Graph API Facebook

Mathieu, Michael: XP

3h00

## 2015-02-11

* Etat de l'art
* Validation de la base de données
* Création d'une application sur Facebook Developer
* Choix des Gems Facebook: Koala pour Graph API, Devise et OmniAuth pour authentification Facebook
* Création de la base de données : migrations et modèles sur Rails

Mathieu, Michael, Vincent: XP

3h30

## 2015-02-19

* Réalisation de la maquette du site, version papier et version améliorée électronique
* Suppression des fonctionnalités inutiles de Devise (compte standard => inscription, mot de passe perdu, etc.)
* Réalisation du canevas de base du design HTML, choix des couleurs, etc.
* Ajout du contrôleur principal d'accueil du site
* Fonctionnalités d'affichage du profil d'un utilisateur et de listing des utilisateurs: contrôleur de ressource User

Mathieu, Michael, Vincent: XP draft maquette + design //// Mathieu: Rails //// Michael: maquette approfondie //// Vincent: canevas HTML/CSS

2h30

## 2015-02-20

* Base de données : ajout de champs flags pour état de publication d'un événement & fetching des événements d'un utilisateur
* Discussions sur le design CSS
* Préparation contrôleur événement et importation

Mathieu, Michael, Vincent: XP

1h00

## 2015-02-22

* Mathieu [1h15] : listing des tops contributeurs, affichage du nb de contributions dans le profil; utilisation de requête SQL directement, car données + agrégation count + group + left join avec condition
* Pendant ce temps-là, Vincent fait du CSS3 et de la structuration HTML de la page principale, basée sur la maquette

## 2015-02-23/45

* Mathieu [2h00] : listing des événements, détail d'un événement, génération de quelques seeds des données, premiers essais avec bouton d'importation asynchrone d'événements et notification GUI (ajax)

## 2015-02-26

* Michael [6h30] : Utilisation de la gem Koala pour pouvoir authentifier un utilisateur, récupérer un token valide (utilisant l'application Facebook). Récupération des lieux environnant et affichage de leur événements respectifs
* Mathieu [6h30] : intégration de gems DelayedJob pour tâches lourdes en arrière-plan & préparation du canevas pour intégration du code d'importation d'événements avec Koala. //// Modifications des modèles et leurs méthodes de recherche pour meilleur plug'n'play lors de l'intégration du design.

## 2015-02-27

* Tous [1h30] : Application Facebook de test, design, discussions, intégration en partie Koala en tâche de fond, intégration design, ...

## 2015-03-05

* Tous XP [1h30] : Design et dynamisme Javascript et AJAX
* Michael [+1h30] : fetching événements
* Mathieu [+3h30] : suite dynamisme javascript et AJAX (filtre des événements dynamiques avec requête AJAX, cases à cocher exclusive entre les options "all" et les options de détails, etc.)
* Vincent : suite design

## 2015-03-06

[1h30]
* Vincent : design, dynamisme jQuery pour remplir la page après requêtes AJAX
* Michael, Mathieu : tests de déploiement sur serveur externe

## 2015-03-07

* Mathieu [0h45] : listing events dans profil & suppression (dépublication), corrections de problèmes tel que SQL Like
* Vincent [3h+] : scroll infini, google maps API, seeds

## 2015-03-12

[3h00]
* XP: Atelier Capistrano, identifications de problèmes avec les seeds et configurations pour déploiement, tests, etc.

## 2015-03-15

* Michael [3h00] : bases de données cantons

## 2015-03-19

* Mathieu [3h00] : Correction de problèmes avec URL Ajax, formats de dates pour seeding, ...
* Michael [3h00] : Correction date de fin, sélection du canton pour importation, changement BD seeds cantons

## 2015-03-20

* Michael [2h00] : Ajout d'un algo permettant de définir la catégorie selon l'événement. Ajout d'image dans assets pour les événements ne possédant pas d'image. Ainsi on pourra tout de même affiché une image selon la catégorie de l'événement.
* Mathieu [3h00] : 
** Corrections de bugs (filtrage par dates d'événement, URL ajax selon l'URL de l'app Rails, ...), Tests d'importation, Définition des éléments futurs à modifier: design, fonctionnalités, etc. 
** Intégration script d'import d'événements avec tâche et améliorations diverses

## 2015-03-21

* Mathieu [1h30] : nettoyage de la gestion des utilisateurs via Devise et OmniAuth Facebook (routes, fonctionnalité inutilisée comme forcer l'adresse email si non autorisée via FB, etc.), échappement HTML avec résultats AJAX

## 2015-03-26

* Mathieu [4h00] : nettoyage de la tâche d'importation, gestion d'une liste d'événements vides AJAX, recherche et correction de problèmes d'importation d'événements

## 2015-03-27

* Mathieu [7h00] : 
  * Tests en production avec gem delayed_job, recherche et correction de bugs sur le serveur de production (date et version Ruby 2.2.1 bugguée!). 
  * Configuration des images par défaut si cover inexistante dans /public et intégration dans le code. 
  * Correction des bugs d'URL incorrectes en production avec sous-dossier. 
  * Améliorations des fonctionnalités de recherches et filtrage : mode recherche / mode filtrage, sauvegarde/restauration des paramètres via cookies en jQuery.

## 2015-03-28

* Mathieu [1h00] :
  * Titre de l'événement ajouté en "overlay" sur l'image cover
  * Diverses infos dans détails de l'événement
* Michael [2h15] : 
  * Corrections de la base de données pour la table localités
  * Différents tests pour l'api Facebook
  * Gestion des conflits

## 2015-04-01

* Mathieu [2h30]
  * Détection de la première connexion
  * Correction de problèmes avec Devise, Scroll infini, chemins des cookies
  * CSS, cover cliquable, etc.
* Michael [3h00]
  * Changement de design de la page principale uniquement
  * Correction et amélioration du css
  * Correction des merges

## 2015-04-02
* Michael [7h00]
  * Grosse mise à jour du design
  * L'utilisateur est notifié lorsque le fetching des événements est terminé
  * Page utilisateur à été entièrement refaites
La plupart du temps en XP avec Mathieu

* Mathieu [7h00]
  * Image de profil Facebook
  * Animation des notifications et messages de bienvenue / first-login
  * Nettoyage du code, langue + test en production
  * Suppression de tous les événements d'un utilisateur
La plupart du temps en XP avec Michael

## 2015-04-04

* Mathieu [8h00]
  * Nettoyage
  * Corrections de bugs, CSS, ... exp. token CSRF sur des formulaires ajoutés en AJAX
  * Améliorations diverses et variées
  * Ecriture Wiki
  * Re-corrections, re-tests, re-optimisations, re-améliorations ~~> Production everywhere !
  * NB: ce serveur de production est à la ramasse, il refuse des syntaxes Rails valides et fonctionnelles (en développement, testé et approuvé) et arrive à sortir des états de BD inconsistant avec des requêtes SQL qui ne s'exécutent qu'à moitié... ~~> :sweat_drops: 

|
|
|
|
|
v

## The end