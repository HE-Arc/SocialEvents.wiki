# Implémentation et documentation technique

L'implémentation respecte ce qui a été définit dans la [[Conception]]. Toutes les fonctionnalités principales ont été réalisées, avec quelques extensions et améliorations. Les fonctionnalités optionnelles n'ont pas été implémentées, car le budget temps a été dépassé et elles ne répondaient à aucune besoin primordial de l'application.

## Spécificités d'implémentation

Voici quelques spécificités générales de l'implémentation de l'application :
* Base de l'application en Rails avec requêtes et traitements métiers côté Modèles
* Interrogation de services externes : Facebook pour authentification, Graph API Facebook pour événements
* Importation d'événements Facebook par rapport à la localisation actuelle (technologie HTML5)
* Recherche et filtrage d'événements dynamique avec requêtes AJAX
* Scrolling infini dynamique avec requêtes AJAX
* Utilisation de tâches en arrière-plan côté serveur (_background job_)
* Sauvegarde et restauration des paramètres de recherches / filtrage avec des cookies en jQuery
* _Responsive web design_ fait maison

## Dépendances et gems

Le site utilise CoffeeScript, jQuery et jQuery UI pour le dynamisme côté client. Ils sont directement inclus avec Rails.

| Gem et URL | Rôles | 
| ---------- | ---------- |
| Koala 1.11.1 [RubyGem](https://rubygems.org/gems/koala/versions/1.11.1) [GitHub](https://github.com/arsduo/koala) | Gem permettant d'effectuer des requêtes à l'API Facebook Graph, pour récupérer des informations sur des événements publics et des lieux d'événements (localisations). Utilisé pour effectuer un import d'événement depuis Facebook, avec un mot-clé de recherche et une localisation courante (latitude, longiture) |
| Devise 3.4.1 [RubyGem](https://rubygems.org/gems/devise/versions/3.4.1) [GitHub](https://github.com/plataformatec/devise) | Gem offrant la plupart des fonctionnalités pour gérer l'authentification par compte des utilisateurs. Pour SocialeEvents, on n'utilise que la partie de connexion/déconnexion, au travers d'un compte OmniAuth Facebook (cf. Gems ci-dessous) |
| OmniAuth 1.2.2 [RubyGem](https://rubygems.org/gems/omniauth/versions/1.2.2) [GitHub](https://github.com/intridea/omniauth) | Gem offrant le support d'authentification OmniAuth en général et intégrable avec Devise |
| OmniAuth Facebook 2.0.1 [RubyGem](https://rubygems.org/gems/omniauth-facebook/versions/2.0.1) [GitHub](https://github.com/mkdynamic/omniauth-facebook) | Gem offrant le support d'authentification OmniAuth pour Facebook en particulier |
| Delayed Jobs 4.0.6 [RubyGem](https://rubygems.org/gems/delayed_job/versions/4.0.6) [GitHub](https://github.com/collectiveidea/delayed_job) | Gem pour lancer des tâches en arrière-plan. Ces tâches sont insérés dans une table `delayed_jobs` de la base de données et sont consommés par des threads `workers`. Utilisé pour lancer les importations Facebook et la suppression journalière des anciens événements. |
| Daemons 1.1.9 [RubyGem](https://rubygems.org/gems/daemons) [GitHub](https://github.com/thuehlinger/daemons) | Gem exécuter des scripts Ruby en arrière-plan, sous forme de daemon. Utilisé par Delayed Jobs. |
| Delayed Jobs Recurring 0.3.5 [GitHub](https://github.com/amitree/delayed_job_recurring) | Gem pour planifier de manière récurrente l'exécution de tâches en arrière-plan. Utilisé pour nettoyer la base de données quotidiennement, en supprimant les événements passés. |
| jQuery Turbolinks 2.1.0 [RubyGem](https://rubygems.org/gems/jquery-turbolinks/) | Gem pour facilité l'intégration de jQuery et l'exécution de script lors de `window.onload` avec TurboLinks de Rails |
| Capistrano 1.1.2 [RubyGem](https://rubygems.org/gems/capistrano-rails/versions/1.1.2) | Gem pour le déploiement |
| Capistrano Delayed Jobs 1.4.0 [GitHub](https://github.com/platanus/capistrano3-delayed-job) | Gem pour le déploiement avec Delayed Jobs et Capistrano |
| GMaps4Rails 2.1.2 [GitHub](https://rubygems.org/gems/gmaps4rails/versions/2.1.2) | Gem pour intégrer Google Maps et son API en Rails et CoffeeScript |
| jQuery Cookie [GitHub](https://github.com/carhartl/jquery-cookie) | Plugin jQuery pour gérer simplement les cookies en JavaScript côté client |

## Implémentation avec Rails

Ci-dessous quelques précisions sur les codes réalisées.

**Modèles**

| Modèles | Rôles | 
| ---------- | ---------- |
| EventLocation, Event, Identify et Localite | Modèles CRUD pour leurs tables respectives dans la base de données. Les recherches d'événements (profil, accueil) gère différents paramètres de recherche, filtrage et pagination (offset, limit) |
| User | Modèle de l'utilisateur, géré par Devise, et étendu pour gérer l'authentification OmniAuth par Facebook, avec le modèle User et Identity |

**Contrôleurs**

| Contrôleurs | Rôles | 
| ---------- | ---------- |
| Application | Contrôleur de l'application, étendu par chaque contrôleur, qui vérifie des informations globales sur l'utilisateur connecté ou non |
| Event | Gestion CRUD des événements, avec détail d'un événement, suppression d'un ou plusieurs événements. La création des événements se fait par importation, qui lance une tâche asynchrone d'importation |
| Main | Contrôleur principal de l'index, effectuant le rendu de la page d'accueil avec événements, filtres, etc. Ce contrôleur est ensuite appelé en asynchrone avec réponse JSON pour le filtrage/recherche/scrolling dynamique côté client. |
| OmniAuthCallback | Contrôleur de callback pour effectuant l'authentification à Facebook, avec création/màj du compte dans la base de données locale. |
| User | Gère l'affichage du profil, avec mise à jour possible en JSON |

**Vues**

| Vues | Rôles | 
| ---------- | ---------- |
| Layout application | Défini la structure de base de la page. Charge les assets JavaScript et CSS.. Gère l'affichage des notices et des informations de première connexion. *Définit des variables globales JS pour utiliser des informations Rails côté JS lors de traitements AJAX* |
| Events/Show | Affiche les détails d'un événement avec une carte GMaps |
| Users/Show | Affiche le profil d'un utilisateur avec ses événements importés. Si l'utilisateur regarde son profil, il peut importer d'autres événements en asynchrone (avec information de status) et il peut supprimer des événements importés |
| Main/Index | Affichage principal des événements avec recherche, filtrage, scroll infini, etc. Données ajoutées dynamiquement en asynchrone, côté JavaScript |

**Tâches en arrière-plan Delayed Jobs**

| Tâches | Rôles | 
| ---------- | ---------- |
| Delete Event | Tâche en arrière-plan qui supprime, quotidiennement, tous les événements plus vieux que la date du jour |
| Import Event | Tâche principale s'occupant d'importer en arrière-plan des événements de Facebook pour un utilisateur particulier. Effectue des requêtes à l'API Graph avec la gem Koala et gère les résultats pour insérer des localisations et des événements dans la base de données (sans duplicata). |


**Configurations**

| Configurations| Rôles | 
| ---------- | ---------- |
| Environments/Production, Deploy/production | Configuration du mode production sur le serveur de déploiement (via capistrano) |
| Initializers/Delayed_Job, Initializers/Tasks | Initialisation des tâches en arrière plan, avec configuration des logs `log/delayed_jobs.log` & des tâches planifiées récurrentes. |
| Initializers/Assets | Configuration des fichiers JavaScript pour GMail à précompiler. Ces fichiers sont ensuite utilisés dans une seule vue, avec une remplissage de contenu d'une zone `yield` du layout de l'application. |
| Initializers/Devise | Initialisation de Devise |
| App.yml | Configuration des secrets de l'application, non inclus dans Git. Comprend par exemples les clés d'API Facebook |

**Assets**

| Assets | Rôles | 
| ---------- | ---------- |
| Javascript/Global, Javascript/Gmaps | Ressources JavaScript de l'application. Les traitements principaux se font dans les fichiers `main` (page principale avec recherche, filtre, scroll infini, ...), `events` (détails d'un événement) et `users` (profil et importation asychrone). Les codes sont en CoffeeScript et utilise jQuery pour des manipulations DOM, AJAX, des animations, etc. |
| Stylesheets/Style, Stylesheets/EventsSE | Feuilles de style CSS personnalisées pour Social Events. Utilise CSS3 + HTML5, offrant quelques animations sans Javascript. Optimisé pour Google Chrome et compatible avec Firefox et InternetExplorer (dernières versions). **Design responsive avec 2 breakpoints donc 3 types de terminaux différents : desktop, tablet, phone.** |
| Public/Images | Images statiques représentant des couvertures d'événements par défaut, utilisées lorsqu'un événement n'a pas de couverture |

## Base de données

Le modèle de données respecte correspond à celui [[définit lors de la conception|Conception#base-de-donn%C3%A9es]], avec l'ajout d'une table `Identity` servant à l'authentification Facebook au travers de Devise+OmniAuth, et d'une table `Locality`, correspond aux correspondances NPA-Localités-Cantons de Suisse pour remplir le champ canton des événements de Facebook.

## Graph API et importation d'événements

Avant de pouvoir récupérer les événements Facebook depuis leur API, il est nécessaire de créer une application Facebook via leur site web dédié aux développeurs : [Facebook Developer](https://developers.facebook.com)

A noter qu'il est indispensable d'avoir un compte Facebook pour pouvoir bénéficier de l'api.

Une fois la configuration de notre application faite, les données peuvent être extraites via la gem Koala. 

API Graph de Facebook est la version web de l'API de Facebook. Nous utiliserons l'API Graph Explorer que Facebook met à disposition sur leur site pour pouvoir tester nos requêtes.

### Processus d'importation

L'objectif de cette importation est de récupérer le maximum d'événements selon la position GPS de l'utilisateur et de son type d'événements.

##### La récupération et le stockage se fera en 6 étapes
 1.  Récupérations des lieux environnants
 2.  Enregistrement du lieux dans la base de données
 3.  Récupérations des événements de ces lieux
 4.  Récupérations des détails de chaque événements
 5.  Requête supplémentaire pour obtenir la "cover image" de l'événement
 6.  Enregistrement de l'événement dans la base de données


La requête la plus intéressante est certainement la première qui permet la récupération des lieux environnants : 

```Ruby
"search?q="+ ERB::Util.url_encode(key_word)+"&type=place&center=" + ERB::Util.url_encode(latitude) + "," + ERB::Util.url_encode(longitude) + "&distance=40000&limit=80"
```

* **key_word** était la catégorie d'événement que l'utilisateur à choisi 
* **latitude et longitude** les coordonnées de l'utilisateur 
* **distance** : Dans un rayon de 40km 
* **limit** : nous limitons la requête à 80 lieux

Après avoir récupéré tous les lieux, nous allons contrôler si chaque lieu possède des événements à venir. Si oui, alors nous les stockons 1 à 1 dans notre base de données.
