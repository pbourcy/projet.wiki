# projet
Rapport par P.B. et C.A.

https://fr.wikipedia.org/wiki/Backgammon


#Algorithme
L'algorithme principale sera une fonction backtrack, qui sera récursive.

### **Récursivité**
La fonction prendra un seul argument, la profondeur "restante".
Le plateau sera donné comme variable globale, puisqu'il change au cours du jeu.
Les dés seront données à l'aide d'une autre fonction que l'on appellera plus tard.
La valeur de l'évaluation de chaque coup sera aussi donnée par une autre fonction que l'on appellera plus tard.

L'algorithme va créer une liste de coup possible a l'aide du fichier `regles.h`

Puis va tester si on peut toujours aller plus profondément dans l'arbre ou non, avec une valeur `profondeur_max` qui ne change pas et une variable `profondeur` qui va augmenter de 1 à chaque passage. Dés que l'on dépasse la valeur de `profondeur_max` on s'arréte et on renvoie la valeur de l'évaluation du coup.

Si `profondeur` ne dépasse pas `profondeur_max`, alors on va appeler backtrack à nouveau pour chaque coup possible.
Donc en utilisant une boucle for, pour chaque coup dans l'éventail de possibilité (pour chaque branche de l'arbre).
A ce moment la on utilise la fonction minmax qui nous permet de possibilité.

#Implémentation

***

L'échiquier sera sous la forme d'un tableau de 24 cases, le joueur ira de +24 a 0, inversement pour l'IA.
Les pions seront représentés par une valeur positive ou négative. Le nombre de pion étant déterminé par la valeur + ou - de la case. Une case ayant pour valeur 0 est vide.

A cela on ajoute 4 entier, `pionsMortJoueur` et `pionsMortAI` que l'on utilise pour stocker la valeur des pions mort (donc exclu du plateau).
`pionsGagneJoueur` et `pionsGagneAI` sert pour compter le nombre de pions sortis du plateau a la fin de la partie. Une fois atteint une certaine valeur la partie stop.

***

Pour déterminer si une case est jouable, nous allons utiliser une fonction `Jouable` qui va d'abord parcourir les 24 cases ou sont les pions sur le plateau. Une fois trouvé, on ajoute dans 3 variables a b c la position du pion ainsi que la valeur d'un dé (a), puis d'un autre (b), et enfin des 2 ensembles (c).
Nous regardons alors si a b c sont des valeurs entre 0 et 24, et si la case n'est pas déjà occupé par plus de 2 pions adverses.
Si ce n'est pas le cas, on déclare que ces cases peuvent être jouées.

Dans le cas ou `pionsMort` Joueur/AI =/= 0, alors tout action autre est stoppé et on ajoute la valeur des dées a partir de 0 ou de 24.

***

Pour déclencher la phase final du jeu, on va utiliser une boucle while qui a chaque tour, va déterminer la position du premier pion dans les 24 cases.
Par exemple pour l'IA ( de 0 a 24 ), on va parcourir la liste, et tant que l'on ne rencontre pas de pion on continue. Si la valeur d'un compteur dans la boucle dépasse 16 (donc que tous les pions sont dans les 6 derniéres cases), alors la phase final du jeu est déclenché avec une variable qui passe de 0 a 1.
On peut ainsi commencer a stocker dans `pionsGagne` Joueur/IA.
