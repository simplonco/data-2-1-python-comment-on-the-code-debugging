---
title: "2.1 Python Comment on the code, debugging..."
description: "Apprends à commenter ton code, à le débugger avec des print() intermédiaires et à enchaîner des méthodes (chaining) en Python."
show_toc: true
---

## Introduction

Au cours de cette ressource, tu exploreras une pratique essentielle dans le domaine de la programmation, qui consiste à documenter ton code. Peu importe le langage de programmation que tu utilises, cette compétence reste fondamentale. Pourquoi est-ce si important ? Il existe plusieurs raisons cruciales à cela. Nous allons les découvrir tout au long de cette ressource.

## Objectifs

- ✅ Comprendre l'importance de commenter son code.
- ✅ Savoir expliquer clairement son code pour les autres développeurs.
- ✅ Maîtriser l'art du "chaining" en Python, c'est-à-dire l'enchaînement de méthodes sur un même objet.
- ✅ Être capable de résoudre des exercices pratiques en utilisant ces compétences.

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.4 Python - Loops"](https://simplonco.github.io/data-1-4-python-loops/)

## Commenter son code

Dans tout langage de programmation, il revêt une grande importance d'expliquer ton code. Pourquoi ? Il existe plusieurs raisons à cela :

* La première raison, c'est d'aider les autres personnes qui vont examiner ton code à avoir une meilleure compréhension de ce qui se passe dans ton code, ainsi que de ton raisonnement.

En effet, nous parlons d'un langage de programmation. Chacun assimile l'apprentissage d'un nouveau langage à sa manière, et cela implique d'acquérir les compétences nécessaires pour comprendre ce que l'on apprend dans ce domaine en tant qu'apprenant.

Ce qui est particulièrement fascinant, c'est que chaque individu peut avoir une approche logique différente. Il est étonnant de constater que même certains de tes camarades, avec qui tu te sens particulièrement connecté, peuvent avoir une logique très différente de la tienne lorsqu'il s'agit de coder.

Il n'y a rien de mal à cela. Au contraire, en partageant et en commentant ton code, tu offres aux autres la possibilité de mieux te comprendre. Cela permet à chacun de comprendre ta démarche en matière de programmation, ce qui peut parfois servir d'inspiration pour les autres.

* Aussi, lorsque tu travailles en groupe, tes camarades n'ont pas forcément le temps ou l'envie de passer du temps à déchiffrer ton code. Pour le bien de tous, il est préférable de commenter ton code, ça permet d'aller à l'essentiel plus rapidement.

* Enfin, une autre raison : fais-le pour toi ! Bien que tu aies codé toi-même ce bout de code, il est très probable que lorsque tu reviendras dessus dans quelques mois, tu n'y comprennes plus rien... Et c'est normal, car depuis, tu as bien évolué aussi...

## Chaining

En Python, il est courant de faire ce qu'on appelle du ... chaining.  
Mais de quoi s'agit-il exactement ?  
Il s'agit d'enchaîner les méthodes les unes après les autres sur un même objet, pour arriver à un résultat souhaité.  
Prenons un exemple:

```python
# Voici ci-dessous une liste. Chaque élément représente un mot. On aimerait que chacun des mots commencent par une majuscule.
song = ['tsamina','mina','eh','eh','Waka','Waka','hee','he','tsamina','mina','zangalewa','this','time','for','africa']

# On fait du chaining et on attribue le résultat à la variable result.
result = " ".join(song).title().split()
print(result)

> ['Tsamina',
 'Mina',
 'Eh',
 'Eh',
 'Waka',
 'Waka',
 'Hee',
 'He',
 'Tsamina',
 'Mina',
 'Zangalewa',
 'This',
 'Time',
 'For',
 'Africa']
```

Ci dessus, on a enchaîné les méthodes les unes après les autres, pour arriver au résultat souhaité.  
A chaque fois qu'il y a une méthode qui est utilisée, l'objet est modifié:

* La première méthode **.join()** permet de joindre les éléments en une seule chaîne de caractères
* La deuxième méthode **.title()** permet de mettre la première lettre de chaque mot en majuscule.
* La troisième méthode **.split()** permet d'ordonner la chaîne de caractères en liste. Si on indique rien entre parenthèses, chaque espace fera office de séparateur.

On se retrouve donc avec une liste, dont chaque élément ont été modifiés.

## Challenge

Dans ce challenge tu vas t'entraîner à commenter ton code, faire du chaining, et bien d'autres choses...

Crée une copie du notebook ci-après et réalise les missions qui s'y trouve : [Python 2.1 Comment on the code, debugging...](https://colab.research.google.com/github/simplonco/data-2-1-python-comment-on-the-code-debugging/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous.

### Mission 1 : Commenter son code

Une clé pour progresser rapidement en Python : commenter le code. On ne te le répètera jamais assez, commente ton code. Cette bonne pratique va te rassurer, car tu comprends ainsi ce qu'il se passe à chaque ligne de code, sans louper d'étapes.

*« Rien ne sert de courir, il faut partir à point. »*

Voici un exemple de code commenté :

![](images/exemple-code-commente.png)

C'est à ton tour de commenter le code ci-dessous.  
Pour t'entraîner, n'hésite pas à faire le calcul de tête, pour savoir combien de fois apparaîtra chaque mot dans la liste `une_macedoine`.

```python
une_macedoine = []

for nectarifaire in range(4, 120, 3):
    if nectarifaire > 40:
        une_macedoine.append("carotte")
        une_macedoine.append("flageolet")
```

### Mission 2 : Débugger son code

Quand tu débutes en Python, un code comme celui de la mission 1 peut vite donner des sueurs froides : on est rapidement perdu par rapport à ce qu'il se passe. Pas de panique ! C'est tout à fait normal.

Dans l'exemple ci-dessous, plusieurs `print()` ont été placés. C'est très utile pour comprendre ce qu'il se passe dans le code.

![](images/exemple-print-intermediaires.png)

Ton objectif dans cette mission, c'est de savoir ce que contient chacune des variables après exécution du code ci-dessous.  
Pour y parvenir, tu as uniquement le droit d'ajouter des `print()` intermédiaires (c'est-à-dire entre les lignes), qui affichent la ou les variables de ton choix. Tu n'as pas le droit d'afficher les variables à la fin de la cellule, ni dans une autre cellule.

```python
joga_bonito = []
joga_bonito_1 = []
compteur = 0

for vvv in "Bonjour":
  for v in vvv:
    bonjour = "¿Hola qué tal amigos?"
    joga_bonito.append((v, bonjour))
  joga_bonito_1.append(v)
  compteur += len(bonjour)
```

### Mission 3 : Calcul

Pour cette mission, inspirée d'un jeu télévisé, combine les variables ci-dessous avec des opérateurs mathématiques (`+`, `-`, `*`, `/`) pour trouver le résultat 466.  
Affecte le résultat à la variable `answer`.  
Attention : chaque variable n'est utilisable qu'une seule fois.

```python
var_1 = 12
var_2 = 20
var_3 = 15
var_4 = 3
var_5 = 30
```

### Mission 4 : Manipulation des objets et de leur type

Concatène les variables ci-dessous pour reproduire la phrase suivante :

`"1 bouche bouche bée qu'1 bouche bouche la bouche de douche de la boucherie."`

Pour y parvenir, tu peux additionner tes variables. Tu peux aussi modifier le type d'une variable, uniquement avec les [fonctions natives (built-in functions)](https://docs.python.org/3/library/functions.html).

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
```

### Mission 5 : Affectation parallèle

En Python, certains objets peuvent contenir d'autres objets. C'est le cas de l'objet de type `tuple`, qui peut contenir plusieurs éléments, qui sont eux-mêmes des objets d'un certain type. C'est le cas ci-dessous, avec un tuple qui contient 3 éléments : 1 `int` et 2 `str`.

Affecte chacune des valeurs contenues dans le tuple à des variables distinctes. Réponds ensuite aux questions suivantes, en indiquant simplement une variable par cellule de code :
- Quel est le nom de l'école ?
- Quelle est la couleur du logo de la Wild Code School ?
- Combien de projets vas-tu réaliser pendant ta formation ?

```python
a_tuple = (3, "Wild Code School", "Rose")
```

### Mission 6 : Compteur

Initialise un compteur qui compte le nombre de fois où la suite de lettres `"on"` apparaît dans la phrase suivante :

```python
phrase = "Ton tonton tond un thon à Thonon."
```

### Mission 7 : Chaining

Enchaîne plusieurs méthodes les unes après les autres (chaining) pour transformer la phrase ci-dessous en :  
`Ah mais vous savez, je ne pense pas qu'il y ait de bonnes ou de mauvaises situations.`  
Tu as le droit d'utiliser plusieurs fois la même méthode.

```python
phrase = "Ah maIS vows SavUZ, je ge PUHSe Pas qw'il y Ait de BoggUS ow de MawVaiSUS siTwatIOHs."
```

### Critères de réussite

* Les exercices ont été correctement résolus

---

[Voir la solution](solution){:.alert-info}
