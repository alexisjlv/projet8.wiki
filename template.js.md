## Liste des fonctions présentes dans template.js

**`function Template() {}`**

Met en place les paramètres par défaut pour toutes les méthodes des templates comme sur le template par défaut.



***



**`Template.prototype.show = function (data) {}`**
* Paramètre : `{object} data` | L'objet qui contient les clés que l'on veut trouver dans le template à remplacer.
* Renvoie: `{string} HTML` | string de l'élément <li>.

Crée un string HTML `<li>` et le renvoie pour le placer dans votre application.
<br>
NOTE : Dans la vraie vie vous devriez utiliser un moteur de template comme Mustache ou Handlebars, néanmoins, ceci est un exemple vanilla JS.
<br><br>
**Exemple :**
view.show({<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id: 1,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;title: "Hello World",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;completed: 0,<br>
});




***



**`Template.prototype.itemCounter = function (activeTodos) {}`**
* Paramètre : `{number} activeTodos` | Le nombre de taches actives.
* Renvoie: `{string} string` | Contient le compteur.

Affiche un compteur de combien de taches restent à compléter.



***



**`Template.prototype.clearCompletedButton = function (completedTodos) {}`**
* Paramètre : `{[type]} completedTodos` | Le nombre de taches complétées.
* Renvoie: `{string} string` | Contient le compteur.

Met à jour le texte à l'intérieur du bouton "Clear completed".



***