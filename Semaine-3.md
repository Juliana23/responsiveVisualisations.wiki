## 02/02

Mise en place du zoom out lorsqu'on clique en dehors de la visualisation. Ce zoom permet de faire un raccourci si on descend trop profondement dans la hiérarchie du TreeMap.

La fonctionnalité a été mise pour tous les niveaux de l'arbre. Si on descend dans la hiérarchie le tooltip ainsi que les numéros se mettent sur les enfants qui ne sont pas encore directement lié avec le parent zoomé.

Gestion du touch sur les smartphones en utilisant la librairie Hammer.js. Au "double-tap" on peut zoomer même si le tooltip est affiché. Au "touchend" le tooltip s'affiche. Il n'y a pas d'évenement de fin car à chaque lancement d'évenement la fonction updateMove vérifie si on a cliqué sur un bloc où il y avait déjà le tooltip d'affiché.

## 03/02

Pour une meilleure lisibilité mise en place, lorsqu'on descend dans la hiérarchie, mettre tout en haut le nom père sur lequel on est ainsi que mettre directement le tooltip en place sur le noeud cliqué.

* **Généricité**

Le but de cette généricité est d'offrir à un développeur des outils pour gérer plus facilement le changement de support pour une visualisation. Suivant le support les interactions ne sont pas les mêmes ainsi que les tailles des écrans. Il faut se demander ce qui serait possible de proposer comme objets générics utilisable suivant n'importe qu'elle visualisation.
Un état de l'art sur l'extension de d3js est nécessaire. Il existe c3js qui étend la librairie d3js et propose des composants génériques.
Il faut réfléchir quelle partie de code est à écrire de façon générique afin de proposer aux développeurs des composants pouvant s'adapter à différents supports. Ce code pourrait par la suite être intégré à C3js. Par exemple un objet générique pour les axes où l'utilisateur n'aurait pas besoin d'appeler cet objet à chaque resize mais c'est cet objet qui s'en chargerait tout seul.

## 04/02

Un premier point utile pour les développeurs serait de pouvoir paramétrer les media queries. Pour cela j'utilise la librairie less. Less est une librairie qui étend le CSS permettant notamment de paramétrer le css.
Le problème est comment faire pour proposer une feuille de style générique et paramétrable sur les media queries.

Création d'une feuille de style générique et paramétrable. Ce fichier est un .less composé de namespace, paramétrables qui sont les classes sur lequelles s'applique le responsive, de périphériques, qui dépendent des tailles min, max, et de l'orientation. Ces tailles sont elles aussi paramétrables.

		@namespaceLabel: .responsive text;
		@namespaceTooltip: .fixed_tooltip ol;

		@xs-min: 321px;
		@sm-min: 768px;
		@md-min: 1024px;
		@lg-min: 1824px;

		@xs-max: 320px;
		@xs-max-o: 768px;
		@sm-max: 1024px;
		
		@phone: ~"only screen and (max-width: @{xs-max})";
		@phone-landscape: ~"only screen and (min-width: @{xs-min}) and (max-width: @{xs-max-o})";
		@tablet: ~"only screen and (min-width: @{sm-min}) and (max-width: @{sm-max})";
		@desktop: ~"only screen and (min-width: @{md-min})";
		@large: ~"only screen and (min-width: @{lg-min})";
		@phone-portrait-strict: ~"only screen and (min-device-width: @{xs-min}) and (max-device-width: @{xs-max-o}) and (orientation: portrait)";
		@phone-landscape-strict: ~"only screen and (min-device-width: @{xs-min}) and (max-device-width: @{xs-max-o}) and (orientation: landscape)";
		@tablet-landscape-strict: ~"only screen and (min-device-width: @{sm-min}) and (max-device-width: @{sm-max}) and (orientation: landscape)";
		@tablet-portrait-strict: ~"only screen and (min-device-width: @{sm-min}) and (max-device-width: @{sm-max}) and (orientation: portrait)";
				
		/* Smartphones (portrait and landscape) ----------- */
		@media @phone {
			@{namespaceLabel} {
				font-size: 20px;
			}
		    @{namespaceTooltip} {
				width: 100px;
				max-width: 100px;
				font-size: 14px;
				line-height: 16px;
			}
		};

Commencement de la création d'un objet générique "axis". Pour le moment les axes s'affichent mais ne sont pas responsive. Le développeur doit fournir plusieurs options afin d'utiliser l'objet.

## 05/02

Il faut regarder pour rendre l'objet axis responsive. Le développeur doit attribuer une taille initiale à son conteneur des axes. Cependant lors de resize ce n'est pas à lui d'attribuer à chaque fois la nouvelle taille du conteneur. Pour cela il faut calculer l'écart entre le conteneur et la taille de l'écran. 
Pour calculer la proportion du conteneur on récupère l'écart entre la taille de l'écran et la taille du conteneur.

		window.innerWidth - my.g().attr("width")
		window.innerHeight - my.g().attr("height")

Une fois que l'on connait l'écart initiale, à chaque resize il faut garder ce même écart et donc soustraire la taille de l'écran par celui-ci.

## 06/02
Création d'un objet générique tooltip avec comme méthode de positionnement: un tooltip créé à l'initialisation et un affichage dynamique du contenu (le tooltip est redessiné à chaque envoie d'un nouveau contenu créé par l'utilisateur).

Création de fonctions dans les objets génériques afin que le développeur puisse créer ses propres évènements sur l'objet. Par défaut les objets ont l'évènement "redraw" qui appelle leur fonction "my.tooltip().draw". Pour utiliser l'évènement "redraw" le développeur à seulement besoin d'écrire la ligne suivante avec les paramètres qu'il souhaite envoyer.

		my.tooltip().trigger("redraw", html);

Cet évènement va redessiner le tooltip avec html comme contenu.
Ces créations d'évènements sont mis en place sur l'objet axis et tooltip.

L'objet tooltip est fonctionnel pour les deux visualisations et retire environ 40 lignes de code de chaque visualisation. L'objet calcul sa position sur la visualisation en fonction du conteneur, si l'utilisateur n'en donne pas.
