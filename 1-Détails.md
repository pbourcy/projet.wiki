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

L'échiquier sera sous la forme d'un tableau de 24 cases, le joueur ira de 1 a 24, inversement pour l'IA.
Les pions seront représentés par une valeur positive ou négative. Le nombre de pion étant déterminé par la valeur absolue de la case. Une case ayant pour valeur 0 est vide.

A cela on ajoute 4 entier, `pionsMortJoueur` et `pionsMortAI` que l'on utilise pour stocker la valeur des pions mort (donc exclu du plateau).
`pionsGagneJoueur` et `pionsGagneAI` sert pour compter le nombre de pions sortis du plateau a la fin de la partie. Une fois qu'un des deux atteint la valeur 15 la partie stop.

***

Pour déterminer si une case est jouable, nous allons utiliser une fonction `Jouable` qui prend pour argument un dé et liste des coups possibles (possiblement vide) qui va d'abord vérifier si il y a des pions morts et leurs mouvement possible. 

Puis parcourir les 24 cases ou sont les pions sur le plateau. Une fois trouvé, on vérifie si le coup est possible pour chaque case ou il y a les pions du joueur/IA. Si c'est possible (<24, pas plus d'un pion adverses), on stock le coup imaginaire dans un tableau avec la case de départ et la case d'arrivé formant un tuple.


***

Pour déclencher la phase final du jeu, on va utiliser une boucle while qui a chaque tour, va déterminer la position du premier pion dans les 24 cases.
Par exemple pour l'IA ( de 1 a 24 ), on va parcourir la liste, et tant que l'on ne rencontre pas de pion on continue. Si la valeur d'un compteur dans la boucle dépasse 16 (donc que tous les pions sont dans les 6 derniéres cases), alors la phase final du jeu est déclenché avec une variable qui passe de 0 a 1.
On peut ainsi commencer a stocker dans `pionsGagne` Joueur/IA.

***

Pour l'évaluation de l'échiquier, pour chaques pions sur une case, on lui multiplie la distance a son camp.
Si il y a des pions sortis on considére qu'ils valent 30 points, s'ils sont morts ils ne valent rien.
On renvoie la somme de la valeur de tous les pions dans le même camp.
