## Liste des fonctions présentes dans model.js

**`function Model(storage) {}`**
* Paramètre : `{object} storage` | Référence à la classe de stockage coté client.

Crée une nouvelle instance de modèle et l'attache au stockage.



***


**`Model.prototype.create = function (title, callback) {}`**
* Paramètre : `{string} [title]` | Titre de la tache.
* Paramètre : `{function} [callback]` | callback à déclencher après que le modèle soit créé.

Crée un nouveau modèle de taches.



***



**`Model.prototype.read = function (query, callback) {}`**
* Paramètre : `{string|number|object} [query]` | La requête correspondant au modèle.
* Paramètre : `{function} [callback]` | callback à déclencher après que le modèle soit trouvé.

Trouve et renvoie un modèle de stockage. Si aucune "query" (requête) n'est donnée, tout va être renvoyé. Si vous passez en paramètre un string ou un nombre, il va simplement chercher l'ID du modèle à trouver. Dernièrement, vous pouvez passer un objet correspondant.


**Examples :**

model.read(1, func); // Va trouver le modèle avec l'ID 1
model.read('1'); // Pareil que précédent
model.read({ foo: 'bar', hello: 'world' }); // Va trouver le modèle avec foo égal à bar et hello égal à world.



***



**`Model.prototype.update = function (id, data, callback) {}`**
* Paramètre : `{number} id` | L'ID du modèle à mettre à jour.
* Paramètre : `{object} data` | Les propriétés à mettre à jour et leur nouvelle valeurs.
* Paramètre : `{function} callback` | callback à déclencher après que la mise à jour soit effectuée.

Met à jour un modèle en lui donnant un ID, donnée à mettre à jour, et un callback à déclencher quand la mise a jour est effectuée.



***




**`Model.prototype.remove = function (id, callback) {}`**
* Paramètre : `{number} id` | L'ID du modèle à retirer.
* Paramètre : `{function} callback` | callback à déclencher après que le retrait soit effectué.

Retire un modèle du stockage.



***


**`Model.prototype.getCount = function (callback) {}`**

Renvoie un compteur de toutes les taches.



***