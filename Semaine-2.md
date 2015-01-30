## TreeMap

### 27/01

Mise en place de la visualisation TreeMap de façon responsive. La visualisation affiche dans un premier temps toutes les feuilles de l'arbre, les parents sont représentés par des couleurs. La fonctionnalité de zoom permet de cibler sur des parents composés d'enfants. On parcourt les noeuds, si la liste des parents du noeud courant contient le parent sur lequel on a cliqué, alors on l'affiche.
Cette approche nous montre pas assez la hiérarchie arborescente.

### 28/01

Pour une meilleure visualisation de la hiérarchie il faudrait ajouter une fonctionnalité avec le mousemove qui affiche la liste des enfants directs et le parent.

### 29/01

Mise en place d'un highlight sur le mousemove lorsqu'on passe sur une cellule. Ce highlight met en évidence la hiérarchie en encadrant toutes les cellules appartenant au parent. Pour cela il faut prendre le parent du noeud sur lequel la souris se trouve ainsi que la liste des parents de tous les autres noeuds et comparer avec le parent du noeud sélectionné afin de savoir si ces noeuds sont des enfants. Chaque noeuds enfants sera plus éclairé que les autres noeuds.
Pour l'encadrement il faut recupèrer les noeuds enfants et chercher les points des extrémités (xMin, yMin, xMax, yMax) de ce groupe de cellules afin d'ajouter un path avec ces points en données.

Mise en place d'un tooltip sur le mousemove qui permet d'afficher la liste des enfants du parent selectionné. Ce tooltip affiche une liste numérotée où chaque numéro est associé à une cellule enfant feuille. Si ce n'est pas une feuille alors le numéro est affiché dans le tooltip mais pas dans la cellule. Le changement de couleur permet de différencier les enfants et de comprendre si jamais aucun numéro n'est inscrit sur les cellules.

### 30/01

Les noms des parents sont placés en bas dans un coin par convention.

Mise en place d'un lien entre les étiquettes et le hover. Lorsqu'on passe sur une cellule feuille, l'étiquette associée dans le tooltip devient plus éclairée que les autres, permettant ainsi de connaître le nom de cette feuille sans forcément chercher à associer le numéro de la cellule au numéro de l'étiquette.

Afin de ne pas faire de sauts en profondeur et par conséquent se perdre dans la hiérarchie, le zoom n'amène que sur une profondeur - 1 à chaque clic.