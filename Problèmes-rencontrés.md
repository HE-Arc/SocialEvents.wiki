# Problèmes rencontrés

Une liste non exhaustive de problèmes rencontrés durant la réalisation du projet, avec leurs solutions.

## Accéder à des informations liées à Rails du côté JavaScript
  * **Problème :** Besoin de connaître l'URL courante du serveur, car des URL AJAX commençant par `/` ramène à la racine du serveur (invalide en production) et celle commençant par l'URL directement dépendent du répertoire courante. ~> Il faut l'URL complète jusqu'à la racine du site !
  * **Solution :** Définir une variable globale `base_url` dans le layout de l'application, qui contient l'URL complète du serveur. Ensuite utiliser cette variable là où nécessaire.
  * **Ce qu'on en retient :** cette solution est utile et généralisée pour connaître l'ID de l'utilisateur ou le token CSRF courante lorsqu'on doit généré des éléments dynamiquement à partir d'une requête AJAX. Après réflexion, il semble être possible d'écrire du code "ERB" qui sera parsé par Rails dans du JS (c'est mieux!). Cependant, lorsqu'on reçoit des résultats en AJAX, cette solution esthétique n'est d'aucune utilité...

## Pipeline graphique ~> Eléments statiques ou assets
  * **Problème :** Accéder à des images d'événements par défaut, qui sont définies lors de l'importation: si l'événement Facebook a une cover, on l'utilise, sinon on utilise une cover par défaut. A première vue, on aurait 2 types d'URL: locales ou externes. Cependant ces cover sont ajoutées dynamiquement en JavaScript, sans aucun accès Rails aux méthodes de gestion de pipeline graphique.
  * **Solution :** N'utiliser que des URL "externes" complètes, même pour les cover locales. Lors de l'importation, on définit le chemin d'une cover par défaut comme étant absolu sur le serveur courant.
  * **Ce qu'on en retient :** cette solution peut poser problèmes lorsqu'on déplace le serveur, il faudra modifier les URL dans la base de données. Une autre solution serait d'incorporer ces images dans les assets, de stocker un chemin relatif vers ces assets et de retourner le chemin absolu en JSON lors d'un appel AJAX

## Pipeline graphique ~> Eviter les surcharges de chargement
  * **Problème :** Pic à plus de 100 requêtes lors de chargements de la page d'accueil. Turbolinks et la pipeline graphique de Rails surcharge inutilement, en chargeant des éléments inutiles (par exemple Google Maps, utile que sur une page).
  * **Solution :** Séparée en deux dossier le code JavaScript : /global est chargé dynamiquement par la pipeline graphique (et donc tout le temps chargé) et /gmaps contient le code chargé uniquement sur la page avec carte (via section de templating `yield`). Ces éléments doivent être pré compilés car hors de la pipeline standard (configuration assets).
  * **Ce qu'on en retient :** ce système d'assets complètement chargé par défaut ne semble pas une solution "efficace", du moins en développement. En production, tout est regroupé dans un fichier et minifié, c'est déjà mieux! On pourrait généraliser ce fonctionnement en chargeant uniquement les codes JavaScripts liés au contrôleur courant... 

## Pipeline & TurboLinks ~> Exécution du code jQuery
  * **Problème :** Code jQuery non exécuté en navigant dans les pages, provient du fonctionnement de TurboLinks qui ne recharge pas la page
  * **Solution :** Utiliser la gem jquery-turbolink qui gère pour nous ce problème. Pourrait aussi être gérée manuellement avec un événement `on page:change`. Comme tous les assets Javascripts sont chargés par turbolinks et la pipeline, on utilise _un balisage par id_ pour connaître la page courante et ne pas faire de traitements JS inutiles sur une page.
  * **Ce qu'on en retient :** Turbo#*!$@

## Dates et leurs formats invalides en production
  * **Problème :** toute date parsée à partir d'un champ texte l'est correctement sur la plateforme de développement mais pas en production, car cela génère une erreur de type [Circular Reference](https://bugs.ruby-lang.org/issues/10314). Ce problème est lié à la version 2.2 de Ruby, en production sur le serveur.
  * **Solution :** Forcer le parsing des dates avec les fonctions de la classe `DateTime`
  * **Ce qu'on en retient :** une version plus récente d'un langage n'est pas forcément plus fiable...

## Méthodes de modèles ActiveRecord non fonctionnelles en production 
  * **Problème :** en production, une ligne telle que `modele.relation.delete_all` ne fonctionne pas alors qu'elle va parfaitement en développement.
  * **Solution :** Eviter de passer par le relation, mais passer directement par le modèle lié `ModèleLié.where(condition clé étrangère).delete_all`
  * **Ce qu'on en retient :** rien, la solution de secours est moins bonne!

## Requêtes AJAX ~> Paramètres au format invalide en GET
  * **Problème :** les URL de requêtes AJAX sont incorrectes si un des champs qui y est insérés contient un /
  * **Solution :** supprimer les slash de la requête AJAX, cela concerne uniquement la recherche (saisie utilisateur) et les champs remplis par l'application (catégorie par exemple)
  * **Ce qu'on en retient :** une utilisation de paramètres en POST dès le début aurait été plus judicieux car on se retrouve avec des URL de 5+ paramètres où du contenu peut venir de l'utilisateur (échappé bien entendu!)

## Tâches en arrière-plan ~> DelayedJobs et code en cache
  * **Problème :** Exécution d'un ancien code de tâche d'arrière-plan alors que le fichier contenant le code est à jour en production. Ce problème vient d'anciens Jobs qui n'ont pas été correctement arrêtés par les déploiements et tests.
  * **Solution :** arrêter les jobs courants et supprimer les anciens jobs et leurs PIDs (cf. [[Commandes%2C-liens-et-utilitaires]])
  * **Ce qu'on en retient :** sympa