## Liste des fonctions présentes dans store.js

**`function Store(name, callback) {}`**
* Paramètre : `{string} name` | Le nom de la bdd que l'on veut utiliser.
* Paramètre : `{function} callback` | Notre fausse bdd utilise un callback car dans un cas pratique réel nous utiliserions probablement des appels AJAX.

Crée un nouveau objet de stockage coté client et va une collection vide si aucune collection n’existe.



***



**`Store.prototype.find = function (query, callback) {}`**
* Paramètre : `{object} query` | La requête avec laquelle correspondre (ex. {foo: 'bar'})
* Paramètre : `{function} callback` | Le callback à déclencher quand la requête à fini de tourner.

Trouves des objets en se basant sur la requête donnée comme un objet.

**Example :** 

db.find({foo: 'bar', hello: 'world'}, function (data) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// data va renvoyer tous les objets qui ont foo: bar & hello: world dans leurs propriétés.<br>
});
<br>

***




**`Store.prototype.findAll = function (callback) {}`**
* Paramètre : `{function} callback` | Le callback à déclencher après avoir obtenu les données.

Va renvoyer toutes les données des collections.

***





**`Store.prototype.save = function (updateData, callback, id) {}`**
* Paramètre : {object} updateData | La donnée à sauvegarder dans la bdd.
* Paramètre : {function} callback | Le callback à déclencher après la mise à jour.
* Paramètre : {number} id | Un paramêtre optionnel pour entrer l'ID d'un élément à mettre à jour.

Va renvoyer toutes les données des collections.



***




**`Store.prototype.remove = function (id, callback) {}`**
* Paramètre : {number} id | L'id de l'objet à retirer.
* Paramètre : {function} callback | Le callback à déclencher après la sauvegarde.

Va retirer un objet du stockage en se basant sur son ID.



***



**`Store.prototype.drop = function (callback) {}`**
* Paramètre : {function} callback | Le callback à déclencher après la suppression du stockage.

Va supprimer tout le stockage et redémarrer vide.



***