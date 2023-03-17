# Instructions: 
- Chaque exercice est à rendre avant le 01/06/2023, non rendu = 0/20.
- Chaque exercice doit être présent de manière publique dans un repo sur le Github de l'élève, et correctement nommé
> nom_prenom/java_exercice_x

# Barème: 
* (Bonus) Le repo est correctement nommé et accessible: +2 points
* Le code s'exécute et s'importe sans problèmes: 2 points
* Le rendu est fait en avance, avec communication: 2 points
* Autonomie de la résolution: 2 points
* Qualité du code (nommage, propreté, commentaires, pas de doublon etc ...): 6 points
* Le code fonctionne comme demandé: 8 points

# Exos:
1. camelCaseInator
* Un fichier texte, une ligne représentant une phrase en morse à convertir au format camelCase dromadaire.
https://fr.wikipedia.org/wiki/Camel_case

Input: 
* Un fichier texte, une ligne représentant une phrase à convertir

Output: 
* Un nouveau fichier texte, généré au même endroit que le fichier à traduire, incluant la phrase à convertir et sa version convertie. Exemple:

Input:  
I love bananas.  

Output attendu:  
I love bananas -> iLoveBananas.  

Dans le fichier texte: 
La voiture rouge se gare maladroitement  
Les enfants jouent joyeusement dans lherbe  
Le chat noir dort paisiblement sur letagere  
Le professeur explique patiemment le cours  
Les fleurs multicolores embellissent le jardin  
Les oiseaux chantent gaiement dans le ciel  
Les eleves ecrivent silencieusement leurs devoirs  
Les vagues secrasent bruyamment sur la plage  
Les etoiles scintillent magnifiquement dans le ciel  
Le bebe sourit tendrement a sa mere  

2. morse file decoder.  

Input:  
* Un fichier texte, une ligne représentant une phrase en morse à traduire en français.  

Output:  
* Un nouveau fichier texte, généré au même endroit que le fichier à traduire, incluant la phrase à traduire et sa traduction.  
Exemple:  

Input:  
.. / .-.. --- ...- . / -... .- -. .- -. .- ...  

Output attendu:  
.. / .-.. --- ...- . / -... .- -. .- -. .- ... -> I love bananas. 

Dans le fichier text: 
... --- ...  
-... --- -. .--- --- ..- .--- ---  
-.-. --- -- .--. --- -. - / -.-. .- / ...- .-  
-- . .-. -.-. ..  
.- ..- / .-. . ...- --- ..- .-.  
--- ..- ..  
-. --- -.  
.- / -... .. . -. - --- / ...- --- -..- .--  
.--- --- -.-- . ..-.. -..- / -. --- / -.-. --- -- .  
...- .. ... . / .-.. .- / ..-. .-. .- -. -.-. .  

3. Orienté objet. 

Créez une classe nommée "Livre" qui contient les attributs suivants:  
titre (string). 
auteur (string). 
date de publication (string). 
numéro d'identification (int). 
disponibilité (bool). 

Créez une classe nommée "Auteur" qui contient les attributs suivants 
nom (string). 
date de naissance (string). 
nationalité (string). 

Créez une classe nommée "Emprunteur" qui contient les attributs suivants:  
nom (string). 
adresse (string). 
numéro de téléphone (string). 

Un emprunt: 
- Un Emprunteur
- Un livre
- Date d'emprunt
- Date de retour
 
Implémentez des méthodes dans chaque classe pour effectuer les opérations suivantes:  
* Ajouter un nouveau livre, auteur ou emprunteur.  
* Supprimer un livre, auteur ou emprunteur existant.  
* Modifier les attributs d'un livre, auteur ou emprunteur existant.  
* Afficher la liste des livres, auteurs ou emprunteurs existants.  
* Créez une classe "Bibliothèque" qui contient une liste de livres, une liste d'auteurs et une liste d'emprunteurs. Implémentez des méthodes * * pour effectuer les opérations suivantes:  

* Ajouter un nouveau livre, auteur ou emprunteur à la bibliothèque.  
* Supprimer un livre, auteur ou emprunteur existant de la bibliothèque.  
* Modifier les attributs d'un livre, auteur ou emprunteur existant dans la bibliothèque.  
* Afficher la liste des livres, auteurs ou emprunteurs existants dans la bibliothèque.  
* Emprunter un livre de la bibliothèque en utilisant le numéro d'identification du livre et le nom de l'emprunteur.  
* Retourner un livre emprunté à la bibliothèque en utilisant le numéro d'identification du livre.  
* Testez votre programme en créant plusieurs livres, auteurs et emprunteurs, en les ajoutant à la bibliothèque, en empruntant et en retournant des livres, et en affichant les informations de chaque objet.  

3. calculatrice

Input:  
* Un fichier texte, une ligne représentant un calcul à effectuer

Output:  
* Un nouveau fichier texte, généré au même endroit que le fichier à calculer, incluant le calcul et le résultat. 
Exemple:  

Input:  
5 * -0.33  
10 + 3 * 10

Output attendu:  
5 * -0.33 =  -1.65  
10 + 3 * 10 = 40

Doit: 
* Gérer la priorité, les nombres négatifs, les nombres à virgule et les 4 opération de bases, le tout en POO.


5. (bonus) BECOME IMMORTAL - (to be written)


