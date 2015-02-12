## 09/02

Création d'un objet brush qui se charge de créer les objets axis pour s'afficher.
Création d'un objet event, qui fait le lien entre les différents évènements touch et mouse. Il faudrait que l'objet event renvoie toujours le même type d'objet pour que le développeur sache comment récupérer ses arguments.

## 10/02

Création d'un objet selector qui se charge de l'affichage des parents sur tous les niveaux.
Commencement de la rédaction du rapport avec l'élaboration du plan : 

		-Introduction
		-Etat de l'art
		 -Les visualisations pour mobiles et tablettes
		 -Les visualisations responsives
		 -Les extensions de d3
		-Problématique
		 -Comment passer d'un support à un autre
		  -Problème de précision
		  -Problème des évènements
		  -Visualisation TimeLine
		  -Visualisation TreeMap
		 -Avantages suivant le support
		  -Les ordinateurs
		  -Les smartphones
		-Travail préliminaire
		 -Visualisation TimeLine
		 -Visualisation TreeMap
		  -Objet selector
		-Travail sur le responsive
		 -Création d'objets génériques
		  -Objet tooltip
		  -Objet axis
		  -Objet brush
		  -Objet event
		 -Utilisation des medias queries
		  -Différentes valeurs suivant les supports
		  -Medias queries configurables avec less
		-Références
		-Annexes

## 11/02

L'objet selector se met à jour si on zoom mais ne redimensionne pas l'encradrement lorsque nous faisons un resize de la fenêtre.
Correction du bug lors du resize pour le redimensionnement des encadrements.

Mise en place d'un objet event commum renvoyé par l'objet générique event. Si l'objet event est de type Touch Event ou Hammer Event il est transformé en MouseEvent et est renvoyé au développeur sur un faux évènement. Pour le Hammer Event comme il est encapsulé je récupère event.gesture.srcEvent et le transforme ensuite.

Pour que les variables soient configurables à partir de JavaScript je récupère toutes les propriétés du ficher less, les parses pour n'obtenir que les variables avec key, value, je génère les setters et getters où les setters appliquent la fonction less.modifyVars. Le problème est si on appelle plusieurs setters les uns après les autres le fichier less est rechargé et écrase à chaque fois les valeurs précédentes. Il faut trouver une astuce pour que le fichier less ne soit chargé qu'une fois et à la fin.

## 12/02

Correction bug sur l'objet selector, les labels ne s'enlevaient pas s'il n'y avait pas assez de place dans la cellule. Mise en place du titre parent au milieu du conteneur de selector en prenant en compte la taille du conteneur parent et le gap entre le conteneur parent et le conteneur de selector. C'est donc l'objet selector qui gère l'emplacement du titre sans que le développeur ne précise la position ou la taille des conteneurs.
