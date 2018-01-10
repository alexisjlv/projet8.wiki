# Structure du projet 

Le projet est structuré comme suit :

* `readme.md` Contient les informations affichées en dessous des fichiers sur Github
* `package-lock.json` & `package.json` Informations pour permettre a npm de construire le dossier node_modules avec les modules du projet
* `license.md` Type de license du projet
* `index.html` Contient la strucutre HTML de base du projet
* `.gitignore` Contient les fichiers à ignorer dans Github
* `test/` Contient les tests unitaires
  * `ControllerSpec.js` Contient les tests unitaires
  * `SpecRunner.html` Contient le HTML de la page des tests unitaires

* `node_modules/` Contient les modules importés via npm
  * `jasmine-core/` Module de tests unitaires
  * `todomvc-app-css/` CSS de l'app todoMVC
  * `todomvc-common/` Contient des utilitaires communs à todoMVC

* `js/` Contient les modules importés via npm
  * `app.js` Crée une nouvelle liste
  * `controller.js` Gère toutes les fonctionnalités / évènements de l'app
  * `helpers.js` Aide le controller / gère des logiques
  * `model.js` Gère le modèle
  * `store.js` Gère les sauvegardes / modifications et génère les ID
  * `template.js` Template des taches
  * `view.js` Gère la vue