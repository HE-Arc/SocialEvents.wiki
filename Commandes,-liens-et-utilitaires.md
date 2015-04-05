# Commandes, liens, utilitaires, ...

Reset de la BD:

* Depuis schema.rb : `rake db:reset`

* Depuis migrations : `rake db:drop db:create db:migrate db:seed`

En production:

* Déploiement avec Capistrano : `cap production deploy`

* Seed de la BD : ` RAILS_ENV=production rake db:seed`

* Relancer les delayed jobs (fait normalement par Capistrano, mais peut ne pas fonctionner si des tâches sont en cours) : 
  * ` RAILS_ENV=production bin/delayed_job -n8 restart` (8 workers en parallèle)

* Forcer l'arrêt de delayed jobs anciens (qui devraient être arrêtés tout seul mais qui reste quand même et qui garde en cache des ancienne version de code... !):
  * `RAILS_ENV=production bin/delayed_job stop`
  * ` ps -ef | grep delay | grep -v grep | awk '{print $2}' | xargs kill && rm tmp/pids/* `

Référence pour l'arrêt de DelayedJobs qui gardent du code en cache:
  * http://stackoverflow.com/questions/7759543/how-do-i-stop-delayed-job-if-im-running-it-with-the-m-monitor-option
  * http://stackoverflow.com/questions/1971315/delayed-job-performs-not-up-to-date-code

***

Authentification Devise+OmniAuth+Facebook
  * http://sourcey.com/rails-4-omniauth-using-devise-with-twitter-facebook-and-linkedin/
  * https://deepakrip007.wordpress.com/2013/10/28/facebook-connect-integration-using-devise-and-omniauth-in-rails-app/

Faire des COUNT() avec des associations... _Ou comment écrire plus rapidement du code en SQL qu'utiliser Rails_:
  * http://jan.varwig.org/archive/rails-association-collection-size-though-joins
  * https://github.com/HE-Arc/SocialEvents/blob/master/app/models/user.rb

Comparaisons sans casse ILIKE avec Postgres:
  * http://stackoverflow.com/questions/19105706/rails-4-like-query-activerecord-adds-quotes

Injection SQL ou comment les éviter en Rails:
  * http://stackoverflow.com/questions/2962263/rails-sql-injection

Récupérer des éléments dans un tableau avec unicité ~> _pluck_
  * http://stackoverflow.com/questions/9869870/how-to-get-a-single-columns-values-into-an-array

Géolocalisation avec Rails:
  * http://fr.slideshare.net/nebirhos/geolocation-on-rails

Ruby et les dates - Formatage pour les serveurs de production trop à jour et donc buggué:
  * https://hackhands.com/format-datetime-ruby/

Eviter les injections en JavaScript+jQuery comme un boss:
  * http://stackoverflow.com/questions/6544564/url-encode-a-string-in-jquery-for-an-ajax-request
  * https://coderwall.com/p/jt7ysq/encode-string-to-html-entities-via-jquery

Logger les tâches de fond _Delayed Jobs_ et les lancer avec Capistrano:
  * http://stackoverflow.com/questions/6183676/delayed-job-not-logging-in-production
  * https://github.com/collectiveidea/delayed_job/wiki/Delayed-Job-tasks-for-Capistrano-3

Utilisation de _Helpers_ dans des _PORO (Plain Old Ruby Object)_
  * http://stackoverflow.com/questions/22124449/using-actionviewhelpersasseturlhelper-and-asset-path-in-model

![PORO (League of Legends)](http://fc08.deviantart.net/fs70/f/2013/123/3/7/poro1_by_justduet-d63wx6c.png)

Ajouter un nouveau type de données dans _flash session data_ (un nouveau warning ou notice):
  * http://blog.remarkablelabs.com/2012/12/register-your-own-flash-types-rails-4-countdown-to-2013

Facebook Graph API et image de profil, ou comment ajouter facilement un oubli:
  * http://stackoverflow.com/questions/3012905/how-can-i-display-the-users-profile-pic-using-the-facebook-graph-api

***

TurboLinks et jQuery, notre cauchemar à tous:
  * https://coderwall.com/p/ypzfdw/faster-page-loads-with-turbolinks

CoffeeScript pour les débutants:
  * https://css-tricks.com/jquery-coffeescript/
  * http://coffeescript.org/

CSS ~ Image Overlay
  * http://stackoverflow.com/questions/403478/how-to-overlay-images

CSS ~ Balise `pre` qui ne fait pas la même chose sur tous les navigateurs... et maintenant si avec ce hack:
  * https://css-tricks.com/snippets/css/make-pre-text-wrap/