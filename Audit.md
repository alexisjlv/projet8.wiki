# Audit todolist.me


Audit de performance de todolist.me en vue du potentiel scaling de notre application.

Tout d’abord, le site charge de nombreuses images à différents formats, ce qui ralentit grandement le temps de chargement du site, on notera le fichier “texture.png”, qui avec ses 637ms de temps de chargement représente près de 1/6 du total du chargement.
Il y a ensuite la pub qui impacte le temps de chargement, appelant des ressources extérieures.
Le site fait également appel à des API externes, notamment celle de Facebook, twitter et google plus, ce qui génère des chargements supplémentaires.
On notera aussi que le design du site n’est pas responsive, et que il y aurait la possibilité de regrouper tous les icones sur un tileset pour optimiser le chargement.
Pour finire sur les points négatifs, certains évènements d’erreurs déclenchent des “alert()” au lieu de mettre des modales, qui seraient moins intrusives, qui bloquent l’utilisateur le temps de la valider.

Le site est également bien optimisé sur certains points, notamment sur le temps de réponse du serveur, le chargement asynchrone des scripts ce qui garantit de ne pas bloquer la page lors du chargement, une taille du DOM dans la normale, et des fichiers css et javascript qui ont bien étés minifiés pour leur garantir une taille optimale.


Le site se distingue de notre application par le fait qu’il dispose de nombreuses fonctionnalités supplémentaires :
* Revenir en arrière sur différentes actions (notamment la modification et la suppression de tâches)
* Donner des dates a des taches
* Synchroniser les tâches en créant un compte
* Changer l’ordre des tâches
* Possibilité de créer différentes listes de tâches et d’y assigner des tâches
* Intéractions avec les réseaux sociaux twitter / facebook / Google+
* Publicités google ads sur la page
* Liens pour trouver toutes les informations nécessaires à propos / autour du projet


Si nous souhaiterions scaler notre applications pour y incorporer plus de fonctionnalités, notamment celles de todolist.me, il faudrait optimiser : 
* Les images : Si ajout d’images, choisir un format adapté pour un poids minimal et un chargement plus rapide.
* Api externes : Limiter la quantités d’api externes utilisées pour ne pas faire trop de requêtes et ainsi ralentir le chargement de la page.
* Pubs : Penser à une autre façon de générer de l’argent, google ads faisant appel a plusieurs contenus externe, il ralentit le chargement, on notera également que sur smartphone des publicités google ads intrusives redirigent l’utilisateur sur d’autres pages.
* Minifier / compresser les fichiers css et javascript de notre application pour réduire le temps de chargement.
* Déférer / asynchroniser le chargement de certains fichiers css qui bloquent le chargement de la page.
* Utiliser plus de jsdoc pour rendre le projet plus compréhensible.