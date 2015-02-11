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
		-Travail réalisé
		 -Visualisation TimeLine
		 -Visualisation TreeMap
		 -Création des objets génériques
		  -Objet tooltip
		  -Objet axis
		  -Objet brush
		  -Objet event
		-Références
		-Annexes

## 11/02

L'objet selector se met à jour si on zoom mais ne redimensionne pas l'encradrement lorsque nous faisons un resize de la fenêtre.