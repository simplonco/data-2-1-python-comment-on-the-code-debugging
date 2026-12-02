---
title: "2.1 Python Comment on the code, debugging... - Solution"
description: "Apprends à commenter ton code, à le débugger avec des print() intermédiaires et à enchaîner des méthodes (chaining) en Python."
show_toc: true
parent: "2.1 Python Comment on the code, debugging..."
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-1-python-comment-on-the-code-debugging/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Mission 1 : Commenter son code

> C'est à ton tour de commenter le code ci-dessous.  
> Pour t'entraîner, n'hésite pas à faire le calcul de tête, pour savoir combien de fois apparaîtra chaque mot dans la liste `une_macedoine`.

```python
une_macedoine = []                              # On initialise une liste vide

for nectarifaire in range(4, 120, 3):           # On parcourt les nombres de 4 à 119 avec un pas de 3 : 4, 7, 10... 118
    if nectarifaire > 40:                       # On ne garde que les nombres strictement supérieurs à 40 : 43, 46... 118
        une_macedoine.append("carotte")         # On ajoute le mot "carotte" à la fin de la liste
        une_macedoine.append("flageolet")       # Puis le mot "flageolet"

print(len(une_macedoine))   # 52 éléments : 26 "carotte" et 26 "flageolet"
```

Les nombres parcourus qui sont supérieurs à 40 vont de 43 à 118, de 3 en 3 : il y en a (118 - 43) / 3 + 1 = 26. Chaque mot apparaît donc 26 fois, et la liste contient 52 éléments.

## Mission 2 : Débugger son code

> Ton objectif dans cette mission, c'est de savoir ce que contient chacune des variables après exécution du code ci-dessous.  
> Pour y parvenir, tu as uniquement le droit d'ajouter des `print()` intermédiaires (c'est-à-dire entre les lignes), qui affichent la ou les variables de ton choix. Tu n'as pas le droit d'afficher les variables à la fin de la cellule, ni dans une autre cellule.

```python
joga_bonito = []
joga_bonito_1 = []
compteur = 0

for vvv in "Bonjour":
  print("vvv :", vvv)
  for v in vvv:
    bonjour = "¿Hola qué tal amigos?"
    print("bonjour :", bonjour)
    joga_bonito.append((v, bonjour))
    print("joga_bonito :", joga_bonito)
  joga_bonito_1.append(v)
  print("joga_bonito_1 :", joga_bonito_1)
  compteur += len(bonjour)
  print("compteur :", compteur)
```

Les derniers affichages donnent le contenu de chaque variable à la fin de l'exécution :

- `vvv` et `v` valent `'r'` : la boucle parcourt les lettres de `"Bonjour"` une à une, et chaque lettre est une chaîne d'un seul caractère, donc la boucle intérieure ne fait qu'un tour ;
- `bonjour` vaut `'¿Hola qué tal amigos?'` ;
- `joga_bonito` contient 7 tuples, un par lettre : `[('B', '¿Hola qué tal amigos?'), ('o', '¿Hola qué tal amigos?'), ..., ('r', '¿Hola qué tal amigos?')]` ;
- `joga_bonito_1` vaut `['B', 'o', 'n', 'j', 'o', 'u', 'r']` ;
- `compteur` vaut 147 : on lui ajoute 7 fois la longueur de `bonjour`, qui contient 21 caractères (7 × 21 = 147).

## Mission 3 : Calcul

> Pour cette mission, inspirée d'un jeu télévisé, combine les variables ci-dessous avec des opérateurs mathématiques (`+`, `-`, `*`, `/`) pour trouver le résultat 466.  
> Affecte le résultat à la variable `answer`.  
> Attention : chaque variable n'est utilisable qu'une seule fois.

```python
var_1 = 12
var_2 = 20
var_3 = 15
var_4 = 3
var_5 = 30

answer = var_5 * var_3 + var_4 * var_1 - var_2

print(answer)   # 466
```

30 × 15 = 450, 3 × 12 = 36, puis 450 + 36 - 20 = 466. La multiplication est prioritaire sur l'addition et la soustraction : les parenthèses ne sont pas nécessaires.

## Mission 4 : Manipulation des objets et de leur type

> Concatène les variables ci-dessous pour reproduire la phrase suivante :
>
> `"1 bouche bouche bée qu'1 bouche bouche la bouche de douche de la boucherie."`
>
> Pour y parvenir, tu peux additionner tes variables. Tu peux aussi modifier le type d'une variable, uniquement avec les fonctions natives (built-in functions).

```python
var_1 = 1
var_2 = "bouche"
var_3 = "bée"
var_4 = "la"
var_5 = "qu'"
var_6 = "de"
var_7 = "douche"
var_8 = "la"
var_9 = "boucherie."

phrase = str(var_1) + " " + var_2 + " " + var_2 + " " + var_3 + " " + var_5 + str(var_1) \
    + " " + var_2 + " " + var_2 + " " + var_4 + " " + var_2 + " " + var_6 + " " \
    + var_7 + " " + var_6 + " " + var_8 + " " + var_9

print(phrase)
```

`var_1` est un `int` : on ne peut pas l'additionner directement à une chaîne de caractères. La fonction native `str()` le convertit en `str`. Le `\` en fin de ligne permet de poursuivre l'instruction sur la ligne suivante.

## Mission 5 : Affectation parallèle

> Affecte chacune des valeurs contenues dans le tuple à des variables distinctes. Réponds ensuite aux questions suivantes, en indiquant simplement une variable par cellule de code :
> - Quel est le nom de l'école ?
> - Quelle est la couleur du logo de la Wild Code School ?
> - Combien de projets vas-tu réaliser pendant ta formation ?

```python
a_tuple = (3, "Wild Code School", "Rose")

nb_projets, nom_ecole, couleur = a_tuple

print(nom_ecole)    # Wild Code School
print(couleur)      # Rose
print(nb_projets)   # 3
```

L'affectation parallèle attribue les valeurs du tuple aux variables dans l'ordre : il faut donc autant de variables que d'éléments dans le tuple. Dans un notebook, écrire simplement `nom_ecole` comme dernière ligne d'une cellule suffit à afficher sa valeur.

## Mission 6 : Compteur

> Initialise un compteur qui compte le nombre de fois où la suite de lettres `"on"` apparaît dans la phrase suivante :

```python
phrase = "Ton tonton tond un thon à Thonon."

compteur = 0
for i in range(1, len(phrase)):
    if phrase[i - 1] + phrase[i] == "on":   # on regarde chaque paire de lettres qui se suivent
        compteur += 1

print(compteur)   # 7
```

`phrase[i]` donne le caractère situé à la position `i` (tu verras cela en détail dans la ressource sur les chaînes de caractères). On compare chaque caractère avec celui qui le précède : « T**on** t**on**t**on** t**on**d un th**on** à Th**on**on » contient 7 fois `"on"`.

Remarque : la méthode `count()` des chaînes de caractères donne le même résultat en une ligne : `phrase.count("on")`.

## Mission 7 : Chaining

> Enchaîne plusieurs méthodes les unes après les autres (chaining) pour transformer la phrase ci-dessous en :  
> `Ah mais vous savez, je ne pense pas qu'il y ait de bonnes ou de mauvaises situations.`  
> Tu as le droit d'utiliser plusieurs fois la même méthode.

```python
phrase = "Ah maIS vows SavUZ, je ge PUHSe Pas qw'il y Ait de BoggUS ow de MawVaiSUS siTwatIOHs."

resultat = phrase.replace("w", "u").replace("U", "e").replace("g", "n").replace("H", "n").capitalize()

print(resultat)
```

Chaque `replace()` renvoie une nouvelle chaîne, sur laquelle on applique la méthode suivante :
- `replace("w", "u")` corrige « vows », « qw'il », « ow »… ;
- `replace("U", "e")` corrige « SavUZ », « PUHSe », « BoggUS »… ;
- `replace("g", "n")` corrige « ge » et « Bogges » ;
- `replace("H", "n")` corrige « PeHSe » et « siTuatIOHs » ;
- enfin, `capitalize()` met la première lettre en majuscule et toutes les autres en minuscules.
