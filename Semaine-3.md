## 02/02

Mise en place du zoom out lorsqu'on clique en dehors de la visualisation. Ce zoom permet de faire un raccourci si on descend trop profondement dans la hiérarchie du TreeMap.

La fonctionnalité a été mise pour tous les niveaux de l'arbre. Si on descend dans la hiérarchie le tooltip ainsi que les numéros se mettent sur les enfants qui ne sont pas encore directement lié avec le parent zoomé.

Gestion du touch sur les smartphones en utilisant la librairie Hammer.js. Au "double-tap" on peut zoomer même si le tooltip est affiché. Au "touchend" le tooltip s'affiche. Il n'y a pas d'évenement de fin car à chaque lancement d'évenement la fonction updateMove vérifie si on a cliqué sur un bloc où il y avait déjà le tooltip d'affiché.

## 03/02

Pour une meilleure lisibilité mise en place, lorsqu'on descend dans la hiérarchie, mettre tout en haut le nom père sur lequel on est ainsi que mettre directement le tooltip en place sur le noeud cliqué.