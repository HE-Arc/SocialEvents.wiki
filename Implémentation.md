# Implémentation et documentation technique

L'implémentation respecte ce qui a été définit dans la [[Conception]]. Les fonctionnalités optionnelles n'ont pas été implémentées, car le budget temps a été dépassé et elles ne répondaient à aucune besoin primordial de l'application.

## Organisation Rails

## Dépendances et gems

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






Le site utilise CoffeeScript, jQuery et jQuery UI pour le dynamisme côté client. Ils sont directement inclus avec Rails.

## Base de données

Le modèle de données respecte correspond à celui [[définit lors de la conception|Conception#base-de-donn%C3%A9es]], avec l'ajout d'une table `Identity` servant à l'authentification Facebook au travers de Devise+OmniAuth, et d'une table `Locality`, correspond aux correspondances NPA-Localités-Cantons de Suisse pour remplir le champ canton des événements de Facebook.

## Design maison

## 