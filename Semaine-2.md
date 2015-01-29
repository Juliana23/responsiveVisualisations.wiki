## TreeMap

### 27/01

Mise en place de la visualisation TreeMap de façon responsive. La visualisation affiche dans un premier temps toutes les feuilles de l'arbre, les parents sont représentés par des couleurs. La fonctionnalité de zoom permet de cibler sur des parents composés d'enfants. On parcourt les noeuds, si la liste des parents du noeud courant contient le parent sur lequel on a cliqué, alors on l'affiche.
Cette approche nous montre pas assez la hiérarchie arborescente.

### 28/01

Pour une meilleure visualisation de la hiérarchie il faudrait ajouter une fonctionnalité avec le mousemove qui affiche la liste des enfants directs et le parent.

### 29/01

Mise en place d'un highlight sur le mousemove lorsqu'on passe sur une cellule. Ce highlight met en évidence la hiérarchie en encadrant toutes les cellules appartenant au parent. Pour cela je récupère le parent du noeud sur lequel la souris se trouve. Je récupère également la liste des parents de tous les autres noeuds et compare avec le parent du noeud sélectionné afin de savoir si ces noeuds sont des enfants. Chaque noeuds enfants sera plus éclairé que les autres noeuds.
Pour l'encadrement je recupère les noeuds enfants et cherche les points des extrémités de ce groupe de cellules afin d'ajouter un path avec ces points en données.