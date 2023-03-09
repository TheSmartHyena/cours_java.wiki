# Notions de base
## Les bases
Variables
Les variables sont des conteneurs qui stockent des données en mémoire. En Java, une variable doit être déclarée avec un type de données spécifique avant d'être utilisée. Les types de données de base comprennent int (entier), double (décimal), boolean (booléen) et char (caractère).

Exemple:

```java
int x = 5;
double y = 3.14;
boolean isTrue = true;
String test = 'aqzdqzg';
```

Opérateurs
Les opérateurs sont des symboles qui effectuent des opérations sur des variables ou des valeurs. Les opérateurs arithmétiques de base comprennent + (addition), - (soustraction), * (multiplication) et / (division). Les opérateurs de comparaison comprennent == (égal), != (différent), < (inférieur à) et > (supérieur à).

Exemple:

```java
int x = 5;
int y = 3;
int z = x + y; // z vaut 8
boolean isTrue = x == y; // isTrue vaut false
```

Structures de contrôle
Les structures de contrôle sont des blocs de code qui permettent de contrôler l'exécution d'un programme. Les structures de contrôle de base comprennent les instructions conditionnelles if/else et les boucles while et for.

Exemple:

```go
int x = 5;
if (x > 3) {
    System.out.println("x est supérieur à 3");
} else {
    System.out.println("x est inférieur ou égal à 3");
}

for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
```

Fonctions
Les fonctions sont des blocs de code qui peuvent être appelés à partir d'autres parties d'un programme. En Java, une fonction doit être définie avec un type de retour spécifique et peut prendre des paramètres.

Exemple:

```csharp
public int add(int x, int y) {
    return x + y;
}

int result = add(2, 3); // result vaut 5
```

Conclusion
Dans ce cours d'introduction, nous avons abordé les concepts de base de la programmation en Java, notamment les variables, les opérateurs, les structures de contrôle et les fonctions. Ces concepts sont la base de la programmation en Java et sont utilisés dans des programmes plus complexes.

## Les boucles

Les boucles en Java sont utilisées pour exécuter une série d'instructions plusieurs fois. Il existe deux types de boucles en Java : les boucles `for` et les boucles `while`.

1. Boucle for:
La boucle for est utilisée pour exécuter un nombre connu de fois. La syntaxe de la boucle for est la suivante:

```scss
for (initialisation; condition; incrémentation) {
   // instructions à exécuter
}
```

Exemple :

```css
for (int i = 0; i < 10; i++) {
   System.out.println(i);
}
```

1. Boucle while:
La boucle while est utilisée pour exécuter un nombre indéterminé de fois tant que la condition est vraie. La syntaxe de la boucle while est la suivante :

```javascript
while (condition) {
   // instructions à exécuter
}
```

Exemple :

```css
int i = 0;
while (i < 10) {
   System.out.println(i);
   i++;
}
```

Il est important de noter que la condition doit être mise à jour à l'intérieur de la boucle pour éviter une boucle infinie.

J'espère que ce cours vous aide à comprendre les boucles en Java!

### Exercice 1: 
Créer un tableau de 10 entiers et initialiser les éléments du tableau à des valeurs aléatoires comprises entre 0 et 100. Afficher le tableau.

```java
import java.util.Random;

public class Main {
   public static void main(String[] args) {
      Random random = new Random();
      int[] numbers = new int[10];
      
      for (int i = 0; i < numbers.length; i++) {
         numbers[i] = random.nextInt(101);
      }
      
      System.out.print("Tableau : ");
      for (int i = 0; i < numbers.length; i++) {
         System.out.print(numbers[i] + " ");
      }
   }
}
```

### Exercice 2: 
Créer un tableau de mots et afficher le nombre de caractère total de caractère présent dans le tableau.

```typescript
public class Main {
   public static void main(String[] args) {
      int total = 0;
      String[] words = {"Bonjour", "Comment", "Ça", "va"};
      
      System.out.println("Nombre de char : " + total);
   }
}
```

### Exercice 3: 
Créer un tableau de nombres et trouver le plus grand nombre.

```csharp
public class Main {
   public static void main(String[] args) {
      int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
      int max = numbers[0];
      
      for (int i = 1; i < numbers.length; i++) {
         if (numbers[i] > max) {
            max = numbers[i];
         }
      }
      
      System.out.println("Le plus grand nombre : " + max);
   }
}
```

### Exercice 4: 
Implémenter une version simple et non orienté objet du tri rapide: [Lien](https://fr.wikipedia.org/wiki/Tri_rapide)
Entrée: Tableau d'entier avec 1 million d'éléments aléatoire inséré dedans, entier entre 0 et 100000. 
Sortie: Afficher le premier et le dernier élement

### Exercice récursivité
Ecrire un sous-programme récursif qui calcule la somme des n premiers carrés. Par exemple, si
n vaut 3, ce sous-programme calculera 1
2 + 22 + 32

## La POO
La programmation orientée objet (POO) est un paradigme de programmation qui utilise des objets pour représenter des entités du monde réel. En Java, tout est un objet, ce qui signifie que chaque programme Java est un programme orienté objet.

Les quatre concepts fondamentaux de la POO en Java sont les suivants:

1. Classe: Une classe est un modèle pour un objet qui définit les variables d'instance (attributs) et les méthodes qui peuvent être utilisées pour manipuler les variables d'instance.

Exemple de classe:

```csharp
public class Personne {
  String nom;
  int age;

  public Personne(String nom, int age) {
    this.nom = nom;
    this.age = age;
  }

  public void afficherDetails() {
    System.out.println("Nom: " + nom);
    System.out.println("Âge: " + age);
  }
}
```

2. Objet: Un objet est une instance d'une classe. Pour créer un objet, vous devez utiliser le mot-clé `new`.

Exemple de création d'objet:

```java
Personne personne1 = new Personne("Jean", 25);
```

3. Encapsulation: L'encapsulation est le processus de regroupement des variables d'instance et des méthodes qui manipulent ces variables dans une classe. Les variables d'instance ne peuvent être accédées directement que par les méthodes de la classe.

Exemple d'encapsulation:

```csharp
public class CompteBancaire {
  private double solde;

  public CompteBancaire(double solde) {
    this.solde = solde;
  }

  public void deposer(double montant) {
    solde += montant;
  }

  public void retirer(double montant) {
    solde -= montant;
  }

  public double getSolde() {
    return solde;
  }
}
```

Dans cet exemple, la variable d'instance `solde` est déclarée privée, ce qui signifie qu'elle ne peut être accédée directement que par les méthodes de la classe.

4. Héritage: L'héritage est le processus de création d'une nouvelle classe à partir d'une classe existante. La nouvelle classe hérite des variables d'instance et des méthodes de la classe existante et peut ajouter ses propres variables d'instance et méthodes.

Exemple d'héritage:

```typescript
public class Etudiant extends Personne {
  String programme;

  public Etudiant(String nom, int age, String programme) {
    super(nom, age);
    this.programme = programme;
  }

  public void afficherDetails() {
    super.afficherDetails();
    System.out.println("Programme: " + programme);
  }
}
```

5. Le polymorphisme est un concept clé de la programmation orientée objet (POO) en Java qui permet à une classe de prendre plusieurs formes. Cela signifie qu'un objet peut être traité comme s'il était de différents types, ce qui permet une grande flexibilité dans la conception de programmes.

En utilisant des interfaces et des classes abstraites, vous pouvez créer des modèles de conception de programmes qui utilisent le polymorphisme pour offrir une grande flexibilité.

* Polymorphisme avec interfaces: Les interfaces Java sont des spécifications de méthodes. Elles définissent un ensemble de méthodes que les classes implémentant l'interface doivent fournir.

Exemple d'interface:

```csharp
public interface Forme {
  double calculerAire();
  double calculerPerimetre();
}
```

Dans cet exemple, l'interface `Forme` définit deux méthodes qui doivent être implémentées par toutes les classes qui implémentent l'interface. Les méthodes `calculerAire` et `calculerPerimetre` sont des spécifications de méthodes qui décrivent ce que les classes implémentant l'interface doivent faire, mais ne définissent pas comment elles doivent le faire.

Exemple d'implémentation d'interface:

```csharp
public class Rectangle implements Forme {
  private double longueur;
  private double largeur;

  public Rectangle(double longueur, double largeur) {
    this.longueur = longueur;
    this.largeur = largeur;
  }

  public double calculerAire() {
    return longueur * largeur;
  }

  public double calculerPerimetre() {
    return 2 * (longueur + largeur);
  }
}
```

Dans cet exemple, la classe `Rectangle` implémente l'interface `Forme` et fournit des implémentations pour les méthodes `calculerAire` et `calculerPerimetre`. Cela signifie qu'un objet de type `Rectangle` peut être traité comme s'il était de type `Forme`.

* Polymorphisme avec classes abstraites: Les classes abstraites Java sont des classes qui ne peuvent pas être instanciées directement, mais peuvent être utilisées pour définir des modèles pour d'autres classes.

Exemple de classe abstraite:

```csharp
public abstract class Animal {
  protected String nom;

  public Animal(String nom) {
    this.nom = nom;
  }

  public abstract void parler();
}
```

Dans cet exemple, la classe `Animal` est une classe abstraite qui définit un modèle pour les animaux. Elle a une méthode `parler` qui est déclarée mais pas implémentée. Les classes dérivées de `Animal` devront fournir une implémentation pour cette méthode.

Exemple d'implémentation de classe abstraite:

```java
public class Chien extends Animal {
  public Chien(String nom) {
    super(nom);
  }

  public void parler() {
    System.out.println("Le chien " + nom + " aboie.");
  }
}
```

Dans cet exemple, la classe `Chien` étend la classe abstraite `Animal` et fournit une implémentation pour la méthode `parler`. Cela signifie qu'un objet de type `Chien` peut être traité comme s'il était de type `Animal`.

6. Collections: Les collections en Java sont des outils pour stocker et manipuler des groupes d'objets. Les collections courantes incluent les ArrayList, les HashMap et les Sets. Exemple:

```typescript
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> colors = new ArrayList<String>();
    colors.add("Red");
    colors.add("Green");
    colors.add("Blue");

    for (String color : colors) {
      System.out.println(color);
    }
  }
}
```
Dans cet exemple, la classe `Etudiant` hérite de la classe `Personne` et ajoute sa propre variable d'instance `programme` et méthode `afficherDetails()`.

La programmation orientée objet en Java permet de créer des programmes plus modulaires et plus faciles à maintenir. En utilisant les concepts de classe, d'objet, d'encapsulation et d'héritage, vous pouvez créer des programmes qui sont plus efficaces et plus extensibles.


7. Les exceptions en Java sont des événements qui se produisent pendant l'exécution d'un programme et qui perturbent le déroulement normal des opérations. Les exceptions peuvent être gérées à l'aide de la gestion des exceptions, qui permet de détecter et de traiter les erreurs qui se produisent pendant l'exécution d'un programme.

* Types d'exceptions en Java :

- Les exceptions vérifiées : Ce sont des exceptions qui doivent être gérées explicitement. Elles sont vérifiées à la compilation, ce qui signifie que le code qui génère ces exceptions doit être entouré d'une clause try-catch ou être déclaré pour les lancer (throw).
- Les exceptions non vérifiées : Ce sont des exceptions qui n'ont pas besoin d'être gérées explicitement. Elles sont levées à l'exécution et peuvent être interceptées avec une clause try-catch, mais cela n'est pas obligatoire. Les exceptions non vérifiées sont souvent causées par des erreurs dans le code, telles que les erreurs de syntaxe.

* Syntaxe de base de la gestion des exceptions :
La gestion des exceptions se fait à l'aide de trois blocs : try, catch et finally.

- Le bloc try contient le code qui peut potentiellement générer une exception.
- Le bloc catch contient le code qui traite l'exception qui a été générée.
- Le bloc finally contient le code qui sera exécuté qu'une exception soit levée ou non.

Syntaxe :

```javascript
try {
  // code qui peut lever une exception
} catch (ExceptionType e) {
  // code qui traite l'exception
} finally {
  // code qui est exécuté dans tous les cas
}
```

Dans cet exemple, `ExceptionType` est le type d'exception que vous souhaitez intercepter.

* Utilisation des blocs try-catch :
Les blocs try-catch peuvent être utilisés pour gérer des exceptions de deux manières différentes :

- Intercepter une exception : Dans ce cas, le bloc catch contient le code qui sera exécuté si une exception est levée.
Exemple :

```csharp
try {
  int x = 5 / 0; // division par zéro
} catch (ArithmeticException e) {
  System.out.println("Erreur : division par zéro");
}
```

Dans cet exemple, si une exception `ArithmeticException` est levée lors de la division par zéro, le code dans le bloc catch sera exécuté et affichera le message d'erreur "Erreur : division par zéro".

- Lancer une exception : Dans ce cas, le bloc catch contient le code qui lance une nouvelle exception. Cette méthode peut être utilisée pour convertir une exception non vérifiée en une exception vérifiée.
Exemple :

```java
try {
  BufferedReader br = new BufferedReader(new FileReader("file.txt"));
  String line = br.readLine();
  if (line == null) {
    throw new IOException("Le fichier est vide.");
  }
} catch (IOException e) {
  System.out.println("Erreur : " + e.getMessage());
}
```

Dans cet exemple, si le fichier est vide, le bloc catch lancera une nouvelle exception `IOException` avec le message "Le fichier est vide.".

* Utilisation du bloc finally :
Le bloc finally est exécuté qu'une exception soit levée ou non. Il est souvent utilisé pour effectuer des tâches de net