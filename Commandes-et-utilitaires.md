# Rails

Reset de la BD:

* Depuis schema.rb : `rake db:reset`

* Depuis migrations : `rake db:drop db:create db:migrate db:seed`

En production:

* Déploiement avec Capistrano : `cap production deploy`

* Seed de la BD : ` RAILS_ENV=production rake db:seed`