# Conception

## Cahier des charges et fonctionnalités

SocialEvents est une application web qui centralise des événements publics publiés sur Facebook. C'est une application Facebook permettant aux utilisateurs de se connecter avec leurs comptes et d'importer des événements se trouvant proches de leur localisation actuelle. Les événements sont ensuite listés publiquement, sous forme d'une liste à _scroll infini_ avec possibilité de faire des recherches ou de filtrer les résultats. Des événements importés peuvent être supprimés par les utilisateurs. Un compteur de contributions sert à inciter les utilisateurs à importer des événements et figurer dans le top 5 des utilisateurs actifs.

En important des événements, les utilisateurs acceptent que ceux-ci soient liés à leurs comptes (_événement publié par l'utilisateur qui l'importe_) et sont d'accord pour que le site accède à leur localisation. S'ils ne sont pas d'accord, ils n'importe pas d'événements.

D'un _point de vue projet_, l'objectif est de réaliser une application web concrète et fonctionnelle, dans le cadre d'un processus de développement complet, comprenant la réalisation de la logique applicative se basant sur des services externes, du dynamisme côté client et la mise en pratique d'HTML5/CSS3 sans framework externe. 

**Fonctionnalités principales de l'application**
* Authentification avec Facebook
 * Récupération des informations de base de l'utilisateur

* Importation des événements depuis compte Facebook
 * API Graph de Facebook
 * Avec des tâches d'importation en arrière-plan

* Visualisation des événements
 * Recherche des événements
 * Filtrage des événements
 * Liste à scroll infini

* _Programme de fidélisation de l'internaute_ avec un concours des plus grandes contributions en événements

* Suppression des événements 
 * Suppression d'anciens événements échus avec des scripts automatiques en arrière-plan
 * Suppression manuelle d'événements importés par les utilisateurs eux-mêmes

**Fonctionnalités optionnelles**

Ces fonctionnalités sont des idées de fonctionnalités optionnelles, qui ne sont critiques pour l'utilisation du site : 
* Administration: utilisateurs et événements

* Flux RSS

* Google Analytics

* Connexion avec d'autres réseaux sociaux

* Système de commentaires Disqus

_[Mise à jour] Ces fonctionnalités optionnelles n'ont pas été ajoutées à l'application._

## Cas d'utilisation

Le site est accessible pour deux types d'utilisateur :
* Anonyme
* Connecté avec Facebook

Cas d'utilisation pour un utilisateur anonyme:
* Accès à la page d'accueil
* Parcours de la liste des événements
  * Scrolling avec chargement automatique
  * Recherche d'événements
  * Filtrage des événements
* Connexion avec Facebook pour participer à l'application

Cas d'utilisation pour un utilisateur connecté via Facebook:
* Mêmes fonctionnalités pour le parcours des événements
* Accès à sa page de profil pour importer des événements
  * Choix du type d'événements à ajouter, mot-clé pour l'API Graph
  * Lancement explicite de l'importation, correspondant au consentement de l'utilisateur pour l'importation et lien entre ce dernier et les événements importés
  * Retour visuel tant qu'une importation est en cours
* Suppression d'événements importés non désirés (tous ou au cas par cas)
* Participation au _concours des utilisateurs les plus actifs_

## Maquette

Voici la maquette du site telle que définie lors des premières semaines de projet : 

![Maquette](http://image.noelshack.com/fichiers/2015/08/1424423440-maquette.png)

* La zone haute affichera aléatoirement un événement et son image de couverture.

* La zone gauche regroupe les filtres.

* La zone droite permet la recherche et la liste des événements trouvés et/ou filtrés.

_[Mise à jour] Les deux modes d'affichage (grille / liste) n'ont pas été implémentés. Seule le mode liste est réalisé._

## Base de données

Le modèle de la base de données est le suivant :

![Modèle de la base de données](http://image.noelshack.com/fichiers/2015/08/1424423687-model.png)

Ce modèle a pour objectif de stocker les informations récupérées depuis Facebook :

* Les utilisateurs et leurs informations extraites de l'API Facebook
  * Une table `Identity` complète la table utilisateur, représentant une identité unique sur Facebook

* Les localisations d'événements avec les informations les concernant

* Les événements en eux-même, avec un certain nombre d'informations permettant ensuite de les filtrer et rechercher :
  * Titre
  * Description
  * Date de début et de fin
  * Canton, qui n'est pas fourni par Facebook mais qui est récupérée à partir d'une table `Localité` remplie avec la liste des NPA de Suisse, avec leurs cantons respectifs
  * Catégorie de l'événement, qui n'est pas fournie par Facebook mais qui est "définie" lors de l'importation depuis Facebook par une _classification_ basique selon l’occurrence de mots spécifiques à des catégories

Flags particuliers:
* `User.is_fetching` permet de savoir si une importation d'événements est en cours depuis Facebook
* `Evenement.is_published` permet de masquer un événement (_non utilisé, mais prévu pour extension administrative_)

## Responsabilités

Voici les responsabilités définies lors de la conception. Elles définissent quel membre de l'équipe vérifie et valide une fonctionnalité. _Une fonctionnalité particulière n'est pas forcément développée par son responsable._

### Mathieu

* Base de données, migrations, seeds
* Authentification OmniAuth Facebook avec Devise
* Création des méthodes des contrôleurs/modèles pour gestion des événements et top contributeurs

### Michael

* Maquette
* Facebook Graph API avec Koala
* Design CSS

### Vincent

* Design CSS
* Application Facebook Developer
* Contenu des pages et dynamisme de l'application avec JavaScript

## Dépendances

Le projet est réalisé avec Ruby On Rails 4.1. En développement, Ruby est en version 2.1 sur Nitrous. En production, Ruby est en version 2.2.

Différentes dépendances sont nécessaires pour réaliser ce projet :

* Application Facebook Developer

* Gems Ruby permettant d'effectuer des authentifications Facebook et des requêtes sur l'API Graph
  * Gem Devise couplée à OmniAuth pour l'authentification
  * Gem Koala pour Graph API

* Gem Capistrano pour le déploiement en production

* Gem DelayedJobs pour réaliser des tâches en arrière-plan, sans bloquer l'application Rails

* CoffeeScript & JQuery, intégrée à Rails pour le dynamisme côté client 
  * AJAX
  * Manipulations DOM
  * Animations

_Aucune dépendance concernant le design : l'objectif est de le réaliser de manière personnalisée en HTML5/CSS3/Javascript, sans framework externe._