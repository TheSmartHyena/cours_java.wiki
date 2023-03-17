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

Supposons que nous souhaitons développer un programme de gestion de restaurants. Nous avons besoin de classes pour représenter des objets tels que des menus, des plats, des commandes et des clients.

Voici les instructions pour l'exercice :

1. Créez une classe nommée "Plat" qui contient les attributs suivants :
- nom (string)
- description (string)
- prix (double)
2. Créez une classe nommée "Menu" qui contient les attributs suivants :
- nom (string)
- description (string)
- liste des plats (vector de Plats)
3. Créez une classe nommée "Client" qui contient les attributs suivants :
- nom (string)
- adresse (string)
- numéro de téléphone (string)
4. Créez une classe nommée "Commande" qui contient les attributs suivants :
- client (Client)
- liste des plats commandés (vector de Plats)
5. Implémentez des méthodes dans chaque classe pour effectuer les opérations suivantes :
- Ajouter un nouveau plat à un menu existant.
- Supprimer un plat d'un menu existant.
- Modifier les attributs d'un plat existant dans un menu.
- Afficher la liste des plats dans un menu.
- Ajouter un nouveau client.
- Supprimer un client existant.
- Modifier les attributs d'un client existant.
- Afficher la liste des clients existants.
- Ajouter une nouvelle commande.
- Afficher la liste des commandes existantes.
6. Créez une classe "Restaurant" qui contient une liste de menus, une liste de clients et une liste de commandes. Implémentez des méthodes pour effectuer les opérations suivantes :
- Ajouter un nouveau menu.
- Supprimer un menu existant.
- Modifier les attributs d'un menu existant.
- Afficher la liste des menus existants.
- Ajouter une nouvelle commande pour un client spécifique en utilisant un menu existant et une liste de plats commandés.
- Afficher la liste des commandes pour un client spécifique.
7. Testez votre programme en créant plusieurs menus, plats, clients et commandes, en les ajoutant au restaurant, en passant des commandes pour des clients spécifiques, et en affichant les informations de chaque objet.