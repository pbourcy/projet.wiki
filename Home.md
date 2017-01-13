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

### **Différentes fonctions**
Les autres fonctions seront :
* `Minmax` Renvoie un int : min ou max
* `Evaluation` Renvoie un int : Une valeur que l'on va comparer a d'autre. 
* `Affichage` Ne renvoie rien.
* `CoupAutorise` Renvoie un booléen 1 ou 0.
Et éventuellement 
* `Creation echiquier` Renvoie un pointeur vers la premiére case du plateau.

#Implémentation

Pour implémenter tout cela, il nous faudra utiliser plusieurs fichiers. Par exemple celui des régles sera un fichier a part.

Nous aurons alors : 
* Un fichier `regles` que l'on appelera pour la fonction `CoupAutorise`
* Un fichier `algorithme` ou il y aura le corps de l'algorithme.
* Un fichier `Affichage` ou sera créé l'échiquier mais ou il sera aussi modifié.
* Un fichier principal `main.c` ou tout sera mis en commun. (remplaçable par un makefile ?).

***

L'échiquier sera sous la forme d'un tableau 10`*`12, 12 pour la largeur, 10 pour le nombre de place possible.
Plutôt que de mettre 5 coup dans une case, on préférera mettre un coup par case, et vérifier ensuite si chaque case de i jusqu'à 5 pour [i][3] est remplie par exemple (pour la colonne 3).
Il peut aussi être sous la forme de deux matrice 5`*`12, avec chacunes des matrices correspondant à la partie haute et basse.

***

La valeur de l'évaluation de chaque case sera calculé a l'aide du fichier régle pour d'abord vérifier si le coup est possible, et ensuite quels sont les autres coups possible à partir de celui la. Il sera calculé a travers différent facteur : 
+ Plus le nombre des coups possibles est grand et/ou réduise le nombre de coups de l'adversaire, plus le score sera élevé.
+ Plus le coup rapproche de la fin de l'échiquier (donc de la fin de notre matrice dans ce cas), plus le score sera élevé.

***

Enfin, les coups pourront être joués grace au fichier `affichage`, ou la machine jouera automatiquement mais l'humain choisira son coup possible parmis une liste proposée, par exemple : 
* 1 3 "->" 2 4
* 1 5 "->" 5 6

1 3 correspond a la premiére case de la 3eme colonne, qui peut aller sur 2 4 car la premiére case est déjà affiché.
Il s'agit de l'implémentation qui nécéssite le plus d'amélioration car l'interface ne sera pas pratique.