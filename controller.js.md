## Liste des fonctions présentes dans controller.js

**`function Controller(model, view) {}`**
* Paramètre : `{object} model` | Le modèle de l'instance.
* Paramètre : `{object} view` | La vue de l'instance.

Prends un modèle et une vue, et agit comme le contrôleur entre eux.



***



**`Controller.prototype.setView = function (locationHash) {}`**
* Paramètre : `{string} ''` | 'active' | 'completed'.

Charge et initialise la vue.


***



**`Controller.prototype.showAll = function () {}`**

Événement à déclencher au chargement. Va obtenir tous les objets et les afficher dans la liste.



***



**`Controller.prototype.showActive = function () {}`**

Rends / affiche toutes les taches actives.



***


**`Controller.prototype.showCompleted = function () {}`**

Rends / affiche toutes les taches complétées.



***



**`Controller.prototype.addItem = function (title) {}`**
* Paramètre : `{string} title` | Titre de l'objet.

Evènement à déclencher quand on veut ajouter un objet (dans la liste).
Simplement envoyer l'objet de l'évènement et il s'occupes de d'insérer dans le DOM et de sauvegarder le nouvel objet.


***


**`Controller.prototype.removeItem = function (id) {}`**
* Paramètre : `{number} id` | L'ID de l'objet que vous voulez retirer du DOM et de la sauvegarde.

En lui donnant un ID, la fonction va trouver l'élément dans le DOM avec l'ID correspondant, le retirer du DOM et également le retirer de la sauvegarde.


***


**`Controller.prototype.removeCompletedItems = function () {}`**

Va retirer tous les objets complétés du DOM et de la sauvegarde.


***


**`Controller.prototype.toggleComplete = function (id, completed, silent) {}`**
* Paramètre : `{number} id` | L'ID de l'élément à compléter / non-compléter.
* Paramètre : `{object} checkbox` | La checkbox sur laquelle on va vérifié si l'état est complété ou non-complété.
* Paramètre : `{boolean|undefined} silent` | Empèche le re-filtrage des objets de la liste.

En lui donnant un l'ID d'un modèle et d'une checkbox (case à cocher), la fonction va mettre à jour l'objet dans la sauvegarde en se basant sur l'état  de la checkbox.


***



**`Controller.prototype.toggleAll = function (completed) {}`**

Va changer l'état de toutes les checkbox (activé / désactivé) et la complétion / non-complétion des modèles.
Envoies juste l'objet de l’événement.


***



**`Controller.prototype._updateCount = function () {}`**

Met à jour les différents éléments de la page qui changent en fonction du nombre de taches restantes.


***


**`Controller.prototype._filter = function (force) {}`**
* Paramètre : `{boolean|undefined} force` | Force une actualisation des taches.

Re-filtre les taches, en se basant sur la route active.


***


**`Controller.prototype._updateFilterState = function (currentPage) {}`**

Met simplement à jour l'état "sélectionné" des des filtres de navigation.


***