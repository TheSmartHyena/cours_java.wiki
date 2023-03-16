# Les vecteurs

## Documentation
[Lien](https://cplusplus.com/reference/vector/vector/)

Les vecteurs sont des structures de données dynamiques en C++. Ils permettent de stocker un ensemble de données de taille variable et de les manipuler facilement à l'aide de fonctions prédéfinies. Dans ce cours, nous allons explorer les bases des vecteurs en C++.

## Déclaration d'un vecteur

La déclaration d'un vecteur se fait en utilisant le type de données à stocker suivi de chevrons (<>), qui indiquent le type de données à stocker dans le vecteur. Par exemple, pour déclarer un vecteur de chaînes de caractères :

```c++
#include <vector>

vector<string> v;
```

Il est également possible d'initialiser un vecteur avec des valeurs au moment de sa déclaration. Pour cela, on utilise des accolades {} contenant les valeurs à stocker :

```c++
vector<int> v = {1, 2, 3, 4, 5};
```

## Ajout d'éléments à un vecteur

Pour ajouter un élément à un vecteur, on utilise la fonction `push_back()` qui ajoute un élément à la fin du vecteur :

```c++
vector<int> v = {1, 2, 3};
v.push_back(4);
```

Le vecteur `v` contiendra alors les valeurs `{1, 2, 3, 4}`.

## Accès aux éléments d'un vecteur

On peut accéder aux éléments d'un vecteur en utilisant l'opérateur `[]`, qui permet d'accéder à l'élément à une position donnée :

```c++
vector<int> v = {1, 2, 3};
cout << v[0] << endl; // Affiche 1
```

Il est également possible d'accéder aux éléments en utilisant une boucle `for` :

```c++
vector<int> v = {1, 2, 3};
for (int i = 0; i < v.size(); i++) {
  cout << v[i] << " ";
}
```

## Suppression d'éléments d'un vecteur

Pour supprimer un élément d'un vecteur, on peut utiliser la fonction `erase()` qui prend en paramètre un itérateur vers l'élément à supprimer :

```c++
vector<int> v = {1, 2, 3};
v.erase(v.begin() + 1);
```

Le vecteur `v` contiendra alors les valeurs `{1, 3}`.

## Taille d'un vecteur

La taille d'un vecteur peut être obtenue en utilisant la fonction `size()` :

```c++
vector<int> v = {1, 2, 3};
cout << v.size() << endl; // Affiche 3
```

## Vidage d'un vecteur

Pour vider un vecteur, on utilise la fonction `clear()` :

```c++
vector<int> v = {1, 2, 3};
v.clear();
```

Le vecteur `v` sera alors vide.

## Conclusion

Les vecteurs sont des structures de données puissantes en C++, qui permettent de stocker et de manipuler facilement des ensembles de données de taille variable. Ils peuvent être utilisés dans de nombreuses applications, de la manipulation de données à la création de jeux. En utilisant les fonctions prédéfinies, il est facile de créer et de manipuler des vecteurs en C++.