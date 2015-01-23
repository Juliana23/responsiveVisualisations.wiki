## Problématique

Ce projet a pour but dans un premier temps d’explorer comment deux visualisations, Line Chart et TreeMap peuvent s’adapter au mieux aux dispositifs sur lesquelles elles s’affichent. Autrement dit comment faire pour rendre ces deux visualisations responsive. Une étude préalable sera nécessaire afin de savoir comment organiser les éléments pour que les données affichées soient pertinentes. Il faudra donc s’interroger sur les problèmes existants pour passer d’un support à un autre, sur les points différents entre visualisations pour mobiles et pour ordinateurs, et enfin sur les avantages de l’utilisation d’un périphérique par rapport à un autre. 


## Etat de l'art - 19/01

### Les visualisations pour mobiles
Dominikus Baur travaille sur les visualisations de données et les interactions mobiles. Il a fait plusieurs projets notamment deux anciens. 
Celui-ci est très bien utilisable sur mobile: http://oecdregionalwellbeing.org/.
Cependant un autre que je ne trouve pas pratique à utiliser sur les smartphones est le suivant: http://selfiecity.net/selfiexploratory/.

Un autre projet qu'il a pu faire met en avant une multitude d'interactions que nous pouvons faire sur une tablette pour un graphique empilé: http://do.minik.us/projects/touchwave.

Ramik Sadana et John Stasko ont aussi fait un projet sur les visualisations multi-touch. Ils ont proposé plusieurs techniques d'interactions pour faire face aux données de masse présentées dans un diagramme de nuage: http://ramiksadana.com/.

La difficulté est de savoir comment tenir au mieux les interactions sur les supports, notamment sur des supports de petites tailles.

### Les visualisations responsive

Différents projets ont commencé à travailler sur les visualisations responsive ayant pour but de créer des visualisations pour différents supports en utilisant le même code source. Gabriel Florit crée des visualisations de données au Boston Globe et parle des difficultés d’adapter les visualisations de données aux différents supports https://source.opennews.org/en-US/articles/boston-globes-gabriel-florit-responsive-visualizat/.


## Line Chart

### 20/01
La visualisation est une timeline pour le moment responsive mais avec aucune interaction.
Certaines interactions faites sur l'ordinateur avec la précison de la souris ne seront pas possible sur les smartphones. Notamment les étiquettes qui s'affichent sur une partie précise de la courbe lorsqu'on passe le doigt ou la souris.

### 21/01
La visualisation offre maintenant des points d'information remplaçant les étiquettes qui s'affichaient à toutes les données de la courbe.
Ces points représentent la moyenne des données de chaque tranche de la courbe. Ils permettent d'obtenir l'allure générale de la courbe. De plus cette fonctionnalité est plus simple à utiliser sur les smartphones.
Pour le zoom, peut-être faudrait-il zoomer seulement lorsqu'on clique sur un noeud.

### 22/01
*  **Les étiquettes**

Les points affichés par tranche sur la courbe représentant la moyenne n'était pas assez intuitif. Pour améliorer il faudrait que l'utilisateur puisse choisir une portion de la courbe afin qu'on lui affiche la valeur de la moyenne associée. Cette fonctionnalité est à évoluer.
Pour que l'utilisateur ait tout de même des informations présentes sur la courbe. J'ai mis en place un curseur qui suit la souris ou le mouvement du doigt afin de présenter une étiquette associée à la valeur de l'abscisse et de l'ordonnée.

*  **La visualisation sur différentes tailles**

Pour résoudre le problème de la lisibilité de la visualisation sur un mobile posé en portrait: j'ai diminué le svg par 2 et agrandi la visualisation par 2 en la translatant vers la droite. Les axes s'adaptent à la taille (divisée par 2) et diminuent le nombre d'information à afficher. On obtient une meilleure lisibilité de la visualisation.
Une autre méthode plus simple d'utilisation et qui permet de s'adapter à plus de supports est l'utilisation des médias queries css3. Ceci permet de mettre à jour le style de visualisation en fonction de la taille de l'écran de manière dynamique. Mise en place également d'une gestion de la quantité d'information sur les axes en fonction de la taille de l'écran.

*  **Fonctionnalité de zoom**

Mise en place d'une fonctionnalité de zoom. L'utilisateur a la possibilité de sélectionner une partie de la courbe qu'il souhaite zoomer.

### 23/01
*  **Les étiquettes**

Soit on affiche une barre verticale qui suit le mouvement (souris ou doigt) et indique la valeur en x et y associé à la position de la souris. Si l'utilisateur souhaite la valeur de la courbe il faut qu'il place la souris ou le doigt sur la courbe.
Soit on affiche un cercle sur la courbe qui suit le mouvement (souris ou doigt) et indique la valeur en x et y associé au point de la courbe.

L'avantage de la première solution est qu'on peut avoir les valeurs de tout ce qu'on souhaite même si le point ne fait pas parti des données. Tandis que la deuxième l'avantage est qu'on peut mettre le curseur n'importe où sur la visualisation on aura forcément les valeurs de l'étiquette associée aux valeurs de la courbe.

*  **Formatage de données**

J'ai fait une fonction qui formate les données afin que celles-ci soient adaptées aux fonctions de la visualisation.