<div class="lesson-hero">
  <span class="eyebrow">PREMIÈRE NSI · PROGRAMMATION PYTHON</span>
  <h1>🧩 Les tableaux en Python</h1>
  <p>Rassembler plusieurs valeurs, accéder à un élément grâce à son indice, parcourir les données, construire de nouveaux tableaux et représenter une grille à deux dimensions.</p>
</div>

:::info Attendus du Bulletin officiel — Première NSI
Lire et modifier une valeur à partir de son indice, parcourir un tableau et construire un tableau par compréhension. Utiliser deux indices pour accéder à une case d’une grille. [Programme de Première NSI](https://www.education.gouv.fr/bo/19/Special1/MENE1901633A.htm)
:::

:::note 🎯 Objectifs de la séance

À la fin de ce chapitre, je suis capable de :

- expliquer ce qu'est un :b[tableau indexé] et le représenter en Python à l'aide d'une `list` ;
- créer un tableau, déterminer sa longueur avec `len()` et lire un élément grâce à son :b[indice] ;
- modifier un élément d'un tableau ;
- parcourir un tableau :b[par élément] ou :b[par indice] avec une boucle `for` ;
- utiliser un :b[compteur] ou un :b[accumulateur] pour traiter des valeurs ;
- construire un nouveau tableau avec une boucle, puis :b[par compréhension] ;
- distinguer une :b[copie] d'un second nom désignant le même tableau ;
- accéder à un élément d'un :b[tableau à deux dimensions] avec `grille[i][j]`.

:::

:::reminder 🌱 Avant de commencer

Nous réutiliserons les [boucles `for`](https://github.com/TheoWillem/OnlineNoteBookNSI/blob/master/cours/boucles.md), les [conditions](https://github.com/TheoWillem/OnlineNoteBookNSI/blob/master/cours/conditions.md) et les [fonctions](https://github.com/TheoWillem/OnlineNoteBookNSI/blob/master/cours/fonctions.md). Tu peux aussi retrouver ces TD dans le catalogue du notebook.

:s[Avant d'exécuter un exemple, essaie de prévoir le contenu du tableau et les valeurs affichées.]

:::

## 1. Pourquoi utiliser des tableaux ?

Imaginons que nous souhaitions mémoriser les points obtenus par cinq joueurs. Nous pourrions créer cinq variables différentes :

```python
score1 = 12
score2 = 8
score3 = 15
score4 = 11
score5 = 17
```

Cette solution devient rapidement peu pratique : :r[il faut créer une variable pour chaque nouvelle valeur], et il est difficile de les parcourir dans une boucle.

Un :b[**tableau**] regroupe plusieurs valeurs dans une seule structure, en conservant leur ordre. Chaque valeur est repérée par une :b[**position**, appelée indice].

```python
scores = [12, 8, 15, 11, 17]
print(scores)
```

En Python, nous utilisons le type :b[`list`] pour représenter les tableaux. Il faut retenir que les :b[listes Python] possèdent quelques possibilités supplémentaires par rapport aux tableaux utilisés en algorithmique.

:::reminder 📌 Tableau et liste

- Un :b[tableau indexé] est une structure de données dont les éléments sont repérés par un indice.
- En Python, on utilise une :g[`list`] pour représenter ce tableau.
- Dans ce TD, nous travaillerons principalement avec des tableaux :b[homogènes] : leurs éléments auront le même type (`int`, `float`, `str`, etc.).

:::

### Créer un tableau

Les valeurs sont écrites entre :b[crochets `[` et `]`], séparées par des virgules.

```python
ages = [15, 16, 17]
prenoms = ["Alice", "Bob", "Chloé"]
temperatures = [18.5, 19.0, 17.8]
vide = []
print(ages)
print(vide)
```

| Écriture | Signification |
|:---:|---|
| `[4, 7, 2]` | Tableau contenant trois entiers. |
| `["rouge", "vert"]` | Tableau contenant deux chaînes de caractères. |
| `[]` | Tableau vide : il ne contient aucun élément. |
| `len(tab)` | Nombre d'éléments du tableau `tab`. |

### Déterminer la longueur avec `len()`

```python
notes = [12, 15, 9, 18]
print(len(notes))  # Affiche 4.
```

La :b[longueur] d'un tableau est le nombre de valeurs qu'il contient, et non son dernier indice.

### 🧪 Exercice 1 — Combien de valeurs ?

Complète la fonction `nombre_elements(tab)` pour qu'elle :g[renvoie le nombre d'éléments] du tableau reçu en paramètre, même s'il est vide.

```python:ex-tableaux-longueur
def nombre_elements(tab):
    """Renvoie le nombre d'éléments de tab."""
    # Complète la fonction.
    pass

print(nombre_elements([4, 5, 6]))
```

```python-test:ex-tableaux-longueur
assert nombre_elements([4, 5, 6]) == 3, "Le tableau contient 3 éléments."
assert nombre_elements([]) == 0, "Un tableau vide a une longueur de 0."
assert nombre_elements([42]) == 1, "Un tableau avec une valeur a une longueur de 1."
assert nombre_elements([10, 20, 30, 40, 50]) == 5, "Le tableau contient 5 valeurs."
print("✅ Le nombre d'éléments est correct !")
```

:::collapsible 💡 Indice 1 — Une fonction déjà connue

Quelle fonction Python utilisons-nous pour connaître la longueur d'une chaîne de caractères ou d'un tableau ?

:::

:::collapsible 🔍 Indice 2 — Renvoyer la longueur

La fonction peut renvoyer directement `len(tab)` avec `return`.

:::

## 2. Accéder à un élément grâce à son indice

Chaque élément du tableau possède un :b[indice]. :s[Le premier indice est `0`, pas `1`.]

Prenons ce tableau :

```python
scores = [12, 8, 15, 11, 17]
```

| Valeur | `12` | `8` | `15` | `11` | `17` |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Indice | `0` | `1` | `2` | `3` | `4` |

Pour obtenir la valeur placée à un indice donné, nous écrivons `nom_du_tableau[indice]`.

```python
scores = [12, 8, 15, 11, 17]
print(scores[0])  # 12 : première valeur.
print(scores[2])  # 15 : troisième valeur.
print(scores[4])  # 17 : cinquième valeur.
```

:::warning ⚠️ Un indice hors du tableau

Un tableau de longueur `5` possède les indices :b[`0`, `1`, `2`, `3` et `4`]. Son dernier indice est donc :b[`len(tab) - 1`].

L'expression `scores[5]` provoquerait une :r[`IndexError`] : il n'existe pas d'élément d'indice `5`.

:::

### Accéder au dernier élément

Il est possible de récupérer le dernier élément d'un tableau :b[non vide], quelle que soit sa longueur :

```python
scores = [12, 8, 15, 11, 17]
dernier_indice = len(scores) - 1
print(scores[dernier_indice])  # 17
```

:::info 💡 Et les indices négatifs ?

Python accepte aussi `scores[-1]` pour lire le dernier élément. C'est une particularité pratique des listes Python, mais nous privilégierons ici les indices de `0` à `len(tab) - 1` pour comprendre le fonctionnement d'un tableau indexé.

:::

### 🧪 Exercice 2 — Retrouver la dernière valeur

Écris la fonction `dernier_element(tab)` qui :g[renvoie la dernière valeur] du tableau. On suppose que le tableau contient au moins un élément.

Pour cet exercice, utilise :b[`len(tab) - 1`] pour calculer l'indice.

```python:ex-tableaux-dernier
def dernier_element(tab):
    """Renvoie la dernière valeur d'un tableau non vide."""
    # Complète avec len(tab) et un indice.
    pass

print(dernier_element([3, 5, 8]))
```

```python-test:ex-tableaux-dernier
assert dernier_element([3, 5, 8]) == 8, "La dernière valeur est 8."
assert dernier_element([42]) == 42, "Un tableau d'une case possède une dernière valeur."
assert dernier_element([0, -4, 9, 2]) == 2, "Le résultat doit dépendre de la longueur."
print("✅ Le dernier élément est correctement trouvé !")
```

:::collapsible 💡 Indice 1 — Le dernier indice

Pour une longueur de `4`, quel est le dernier indice ? Et pour une longueur de `1` ?

:::

:::collapsible 🔍 Indice 2 — Accéder à la case

La valeur cherchée se trouve dans `tab[len(tab) - 1]`.

:::

## 3. Modifier un élément du tableau

Contrairement à une chaîne de caractères, une liste Python est :b[**modifiable**] : nous pouvons remplacer la valeur située à un indice.

```python
notes = [10, 8, 14]
notes[1] = 12
print(notes)  # [10, 12, 14]
```

Ici, `notes[1] = 12` :g[remplace] la valeur à l'indice `1`. La longueur du tableau reste la même.

| Instruction | Effet |
|:---:|---|
| `notes[0]` | :b[Lit] la première valeur. |
| `notes[0] = 15` | :b[Remplace] la première valeur par `15`. |
| `notes[0] == 15` | :b[Compare] la première valeur à `15` et produit un booléen. |

:::warning ⚠️ Modifier n'est pas ajouter

L'instruction `notes[3] = 18` ne permet :r[pas] de créer une nouvelle case si le tableau ne comporte que trois éléments : elle provoque une `IndexError`.

Nous verrons plus loin comment construire un tableau en ajoutant progressivement des valeurs.

:::

### 🧪 Exercice 3 — Corriger une note

Crée la fonction `corriger_note(notes, indice, nouvelle_note)` qui :b[modifie le tableau reçu en paramètre] à l'indice indiqué, puis :g[renvoie ce même tableau].

On suppose que l'indice est valide.

```python:ex-tableaux-modifier
def corriger_note(notes, indice, nouvelle_note):
    """Modifie une note et renvoie le tableau reçu."""
    # Modifie une seule case puis renvoie notes.
    pass

mes_notes = [10, 8, 14]
print(corriger_note(mes_notes, 1, 12))
```

```python-test:ex-tableaux-modifier
tab = [10, 8, 14]
resultat = corriger_note(tab, 1, 12)
assert tab == [10, 12, 14], "Le tableau reçu doit être modifié."
assert resultat is tab, "La fonction doit renvoyer le même tableau."
autre = [5, 9]
corriger_note(autre, 0, 18)
assert autre == [18, 9], "La modification doit fonctionner pour un autre indice."
print("✅ La bonne case du tableau est modifiée !")
```

:::collapsible 💡 Indice 1 — Utiliser un indice variable

L'indice de la case à modifier est donné par le paramètre `indice`. Il ne faut pas toujours modifier la première case.

:::

:::collapsible 🔍 Indice 2 — Affectation à une case

Utilise `notes[indice] = nouvelle_note`, puis `return notes`.

:::

## 4. Parcourir un tableau avec une boucle `for`

Nous savons maintenant lire une case du tableau. Mais comment traiter :b[toutes les cases], sans écrire une instruction pour chacune ?

Comme pour les chaînes de caractères, il existe deux façons de parcourir un tableau.

### Parcours direct : par élément

La variable de la boucle prend successivement :b[chaque valeur] du tableau.

```python
scores = [12, 8, 15]
for score in scores:
    print(score)
```

Le programme affiche `12`, puis `8`, puis `15`. On parle de :g[**parcours par élément**]. Le nom `score` désigne ici la valeur traitée à ce tour de boucle.

:::reminder À retenir

Pour lire tous les éléments d'un tableau :

```python
for valeur in tableau:
    print(valeur)
```

:s[Cette forme convient lorsque nous avons besoin des valeurs, mais pas de leurs positions.]

:::

### 🧪 Exercice 4 — Calculer une somme

Écris la fonction `somme_tableau(tab)` qui renvoie :g[la somme de tous les entiers] d'un tableau, sans utiliser `sum()`.

Utilise une variable :b[accumulateur] initialisée à `0`, puis un parcours par élément.

```python:ex-tableaux-somme
def somme_tableau(tab):
    """Renvoie la somme des valeurs de tab."""
    total = 0
    # Parcours tab et ajoute chaque valeur à total.
    return total

print(somme_tableau([4, 6, 2]))
```

```python-test:ex-tableaux-somme
assert somme_tableau([4, 6, 2]) == 12, "4 + 6 + 2 = 12."
assert somme_tableau([]) == 0, "La somme d'un tableau vide est 0."
assert somme_tableau([-3, 8, -2]) == 3, "La fonction doit gérer les nombres négatifs."
assert somme_tableau([7]) == 7, "Un tableau d'une case fonctionne également."
print("✅ La somme de tous les éléments est correcte !")
```

:::collapsible 💡 Indice 1 — Réinvestir les boucles

À chaque passage, `valeur` contient le prochain élément du tableau. Comment mettre à jour un total ?

:::

:::collapsible 🔍 Indice 2 — La boucle

Écris `for valeur in tab:` puis, à l'intérieur, `total = total + valeur`.

:::

### 🧪 Exercice 5 — Compter les nombres pairs

Crée la fonction `compter_pairs(tab)` qui :g[renvoie le nombre d'entiers pairs] présents dans le tableau.

Utilise une boucle `for`, un `if` et un compteur initialisé à `0`.

```python:ex-tableaux-pairs
def compter_pairs(tab):
    """Compte les entiers pairs dans tab."""
    compteur = 0
    # Parcours et compte uniquement les valeurs paires.
    return compteur

print(compter_pairs([3, 8, 10, 5, 0]))
```

```python-test:ex-tableaux-pairs
assert compter_pairs([3, 8, 10, 5, 0]) == 3, "8, 10 et 0 sont pairs."
assert compter_pairs([1, 3, 5]) == 0, "Aucun élément n'est pair."
assert compter_pairs([]) == 0, "Un tableau vide ne contient aucun nombre pair."
assert compter_pairs([-2, -3, 4]) == 2, "-2 et 4 sont pairs."
print("✅ Le compteur de nombres pairs fonctionne !")
```

:::collapsible 💡 Indice 1 — Reconnaître un entier pair

Quel est le résultat de `nombre % 2` pour un nombre pair ?

:::

:::collapsible 🔍 Indice 2 — Condition et compteur

Dans `for valeur in tab:`, ajoute `if valeur % 2 == 0:` puis augmente `compteur` de `1`.

:::

### Parcours par indice : avec `range(len(tab))`

Si nous souhaitons connaître :b[la position] d'un élément ou :b[modifier] les cases, nous pouvons parcourir les indices.

```python
scores = [12, 8, 15]
for i in range(len(scores)):
    print("Indice :", i, "Valeur :", scores[i])
```

Les valeurs de `i` sont `0`, `1` et `2`. L'expression `scores[i]` permet de lire la case correspondante.

| Parcours | Exemple | À privilégier lorsque… |
|---|---|---|
| :b[Par élément] | `for valeur in tab:` | Nous voulons lire les valeurs. |
| :b[Par indice] | `for i in range(len(tab)):` | Nous avons besoin des positions ou voulons modifier des cases. |

:::warning ⚠️ Une modification qui ne fonctionne pas

Observons ce programme :

```python
nombres = [1, 2, 3]
for nombre in nombres:
    nombre = nombre * 2
print(nombres)  # [1, 2, 3]
```

La variable `nombre` change, mais :r[les cases du tableau ne sont pas modifiées] : l'affectation ne porte pas sur `nombres[i]`.

Pour remplacer les valeurs dans le tableau, il faut modifier :g[ses cases par indice].

:::

### 🧪 Exercice 6 — Doubler toutes les valeurs

Complète la fonction `doubler_en_place(tab)` pour qu'elle :b[remplace chaque valeur du tableau par son double]. Elle doit modifier le tableau reçu en paramètre et le renvoyer.

Utilise :b[`for i in range(len(tab))`].

```python:ex-tableaux-doubler
def doubler_en_place(tab):
    """Double les valeurs du tableau reçu."""
    # Parcours les indices et modifie chaque case.
    return tab

valeurs = [1, 3, 5]
print(doubler_en_place(valeurs))
```

```python-test:ex-tableaux-doubler
tab = [1, 3, 5]
resultat = doubler_en_place(tab)
assert tab == [2, 6, 10], "Il faut modifier les cases du tableau."
assert resultat is tab, "Le tableau doit être modifié sur place."
autre = []
assert doubler_en_place(autre) == [], "Un tableau vide reste vide."
negatifs = [-2, 0, 4]
doubler_en_place(negatifs)
assert negatifs == [-4, 0, 8], "Les valeurs négatives et nulles doivent fonctionner."
print("✅ Toutes les cases ont été modifiées !")
```

:::collapsible 💡 Indice 1 — Lire puis modifier la même case

Pour chaque indice `i`, commence par regarder `tab[i]`. Comment y stocker le double de cette valeur ?

:::

:::collapsible 🔍 Indice 2 — Utiliser l'indice

Dans la boucle, affecte `tab[i] = tab[i] * 2`.

:::

### 🧪 Exercice 7 — Rechercher une valeur

Écris la fonction `premiere_position(tab, valeur)` qui renvoie :g[l'indice de la première occurrence] de `valeur`. Si la valeur n'est pas présente, renvoie `-1`.

Pour cet exercice, n'utilise ni `index()` ni `in` : cherche grâce à une boucle et une condition.

```python:ex-tableaux-recherche
def premiere_position(tab, valeur):
    """Renvoie le premier indice de valeur, ou -1 si absente."""
    # Parcours les indices dans l'ordre.
    pass

print(premiere_position([4, 7, 4, 9], 4))
```

```python-test:ex-tableaux-recherche
assert premiere_position([4, 7, 4, 9], 4) == 0, "Il faut renvoyer la première occurrence."
assert premiere_position([4, 7, 4, 9], 9) == 3, "9 est à l'indice 3."
assert premiere_position([4, 7, 4, 9], 8) == -1, "Une valeur absente donne -1."
assert premiere_position([], 5) == -1, "Une recherche dans un tableau vide donne -1."
assert premiere_position([2, 2], 2) == 0, "Les doublons sont possibles."
print("✅ La recherche par indice fonctionne !")
```

:::collapsible 💡 Indice 1 — Tester chaque case

Il faut comparer `tab[i]` à la valeur recherchée. Quand peut-on arrêter la fonction ?

:::

:::collapsible 🔍 Indice 2 — Utiliser `return`

Dans la boucle, si `tab[i] == valeur`, renvoie immédiatement `i`. Après la boucle, renvoie `-1`.

:::

## 5. Construire un nouveau tableau

Nous pouvons créer un tableau dont les valeurs sont calculées par un programme, sans les écrire toutes à la main.

### Ajouter une valeur avec `append()`

La méthode :b[`append()`] permet à une liste Python d'ajouter un élément à sa fin.

```python
premiers = [2, 3, 5, 7]

print(premiers)
print("Longueur du tableau 'premiers' :", len(premiers))

premiers.append(11)

print(premiers)
print("Longueur du tableau 'premiers' :", len(premiers))
```

:::info 💡 Une particularité de Python

La taille d'une liste Python peut évoluer grâce à `append()`. C'est une possibilité pratique du langage, mais ce n'est pas une propriété générale de tous les types de tableaux en informatique.

L'instruction `tab.append(valeur)` :b[modifie `tab`] et renvoie `None` ; elle ne crée pas une seconde liste.

:::

### 🧪 Exercice 8 — Fabriquer les carrés

Crée une fonction `tableau_carres(n)` qui renvoie le tableau des carrés des entiers de `0` à `n - 1`.

Exemple : `tableau_carres(4)` doit renvoyer `[0, 1, 4, 9]`. Utilise une boucle `for` et `append()`.

```python:ex-tableaux-carres
def tableau_carres(n):
    """Renvoie les carrés des entiers de 0 à n - 1."""
    resultat = []
    # Construis progressivement le tableau.
    return resultat

print(tableau_carres(4))
```

```python-test:ex-tableaux-carres
assert tableau_carres(4) == [0, 1, 4, 9], "Les carrés de 0 à 3 sont attendus."
assert tableau_carres(0) == [], "Pour n = 0, le tableau est vide."
assert tableau_carres(1) == [0], "Pour n = 1, seul 0 est inclus."
assert tableau_carres(6) == [0, 1, 4, 9, 16, 25], "La dernière valeur est (n - 1)²."
print("✅ Le tableau de carrés est correct !")
```

:::collapsible 💡 Indice 1 — Utiliser `range()`

Les entiers de `0` à `n - 1` sont fournis par `range(n)`.

:::

:::collapsible 🔍 Indice 2 — Ajouter un carré

Dans la boucle `for i in range(n):`, écris `resultat.append(i * i)`.

:::

### Une écriture plus courte : les tableaux par compréhension

Lorsque nous construisons un tableau à partir des valeurs d'un parcours, Python offre une écriture appelée :b[**compréhension**].

```python
carres = [i * i for i in range(5)]
print(carres)  # [0, 1, 4, 9, 16]
```

| Partie | Signification |
|:---:|---|
| `[` `]` | Créent le nouveau tableau. |
| `i * i` | Valeur à produire pour chaque tour. |
| `for i in range(5)` | Parcours les entiers de `0` à `4`. |

Une compréhension peut aussi :b[ne conserver que certaines valeurs] grâce à un `if` :

```python
pairs = [i for i in range(10) if i % 2 == 0]
print(pairs)  # [0, 2, 4, 6, 8]
```

:s[Lis l'expression dans l'ordre logique : « pour chaque `i` de `range(10)`, si `i` est pair, placer `i` dans le nouveau tableau ».]

:::warning ⚠️ Une compréhension n'est pas une boucle `for` isolée

La compréhension :b[produit directement un nouveau tableau]. La boucle `for` classique, elle, exécute les instructions que nous écrivons dans son corps.

Nous utiliserons les deux formes selon ce que nous cherchons à réaliser.

:::

### 🧪 Exercice 9 — Les multiples de trois

Écris la fonction `multiples_de_trois(n)` qui renvoie, :b[par compréhension], tous les entiers multiples de `3` compris entre `0` inclus et `n` exclu.

Exemple : `multiples_de_trois(11)` doit renvoyer `[0, 3, 6, 9]`.

```python:ex-tableaux-comprehension
def multiples_de_trois(n):
    """Renvoie les multiples de 3 strictement inférieurs à n."""
    # Utilise une compréhension avec for et if.
    pass

print(multiples_de_trois(11))
```

```python-test:ex-tableaux-comprehension
assert multiples_de_trois(11) == [0, 3, 6, 9], "Les multiples de 3 inférieurs à 11 sont attendus."
assert multiples_de_trois(3) == [0], "La borne de fin est exclue."
assert multiples_de_trois(0) == [], "Aucun entier n'est parcouru pour n = 0."
assert multiples_de_trois(13) == [0, 3, 6, 9, 12], "12 doit être inclus lorsque n = 13."
print("✅ Le tableau par compréhension est correct !")
```

:::collapsible 💡 Indice 1 — Produire et filtrer

Commence par `[i for i in range(n)]`. Quel test `if` permet de ne conserver que les multiples de 3 ?

:::

:::collapsible 🔍 Indice 2 — La condition

Complète l'expression avec `if i % 3 == 0` avant le crochet fermant.

:::

## 6. Deux noms peuvent désigner le même tableau

Les tableaux représentés par des listes Python sont des objets :b[modifiables]. Il faut donc faire attention lorsqu'on utilise deux variables.

```python
a = [4, 7, 9]
b = a
b[0] = 100
print(a)  # [100, 7, 9]
print(b)  # [100, 7, 9]
```

Avec `b = a`, :r[aucune copie n'est créée]. Les deux variables font référence au :b[même tableau]. Si l'on modifie ce tableau à travers `b`, le changement est aussi visible à travers `a`.

### Créer une copie indépendante

Si nous voulons deux tableaux indépendants, nous pouvons utiliser la méthode :g[`copy()`] :

```python
a = [4, 7, 9]
b = a.copy()
b[0] = 100
print(a)  # [4, 7, 9]
print(b)  # [100, 7, 9]
```

| Instruction | Résultat |
|:---:|---|
| `b = a` | `a` et `b` désignent le :r[même tableau]. |
| `b = a.copy()` | `b` est un :g[nouveau tableau] indépendant pour des valeurs simples (`int`, `float`, `str`…). |

:::info 💡 Passage en paramètre d'une fonction

Une fonction qui reçoit un tableau peut modifier :b[le tableau d'origine] si elle affecte de nouvelles valeurs à ses cases. C'est ce qui se produit dans `corriger_note` et `doubler_en_place`.

En revanche, une fonction qui crée un nouveau tableau puis le renvoie ne modifie pas automatiquement celui reçu en paramètre.

:::

### 🧪 Exercice 10 — Une copie pour expérimenter

Crée une fonction `copie_avec_zero(tab)` qui :g[renvoie une copie indépendante] du tableau reçu, dont la première case vaut `0`.

Le tableau reçu ne doit pas être modifié. Nous supposons qu'il n'est pas vide.

```python:ex-tableaux-copie
def copie_avec_zero(tab):
    """Renvoie une copie dont le premier élément vaut 0."""
    # Crée une copie indépendante puis modifie-la.
    pass

origine = [4, 7, 9]
print(copie_avec_zero(origine))
print(origine)
```

```python-test:ex-tableaux-copie
origine = [4, 7, 9]
copie = copie_avec_zero(origine)
assert copie == [0, 7, 9], "Seule la première valeur de la copie change."
assert origine == [4, 7, 9], "Le tableau d'origine ne doit pas être modifié."
assert copie is not origine, "La fonction doit créer un nouveau tableau."
autre = [12]
assert copie_avec_zero(autre) == [0], "Le cas d'une seule valeur doit fonctionner."
assert autre == [12], "La source doit rester intacte."
print("✅ La copie est indépendante du tableau d'origine !")
```

:::collapsible 💡 Indice 1 — Éviter de partager le même objet

Que se passe-t-il si tu écris simplement `copie = tab`, puis que tu modifies `copie[0]` ?

:::

:::collapsible 🔍 Indice 2 — Utiliser `copy()`

Écris `copie = tab.copy()`, puis `copie[0] = 0` et `return copie`.

:::

## 7. Les tableaux à deux dimensions

Jusqu'ici, chaque tableau contenait directement des nombres ou des textes. Pour représenter un :b[plateau de jeu], une :b[grille] ou une :b[matrice], nous pouvons construire un :b[tableau de tableaux].

```python
grille = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Le tableau `grille` contient trois tableaux, correspondant à ses trois lignes.

| | Colonne `0` | Colonne `1` | Colonne `2` |
|:---:|:---:|:---:|:---:|
| Ligne `0` | `1` | `2` | `3` |
| Ligne `1` | `4` | `5` | `6` |
| Ligne `2` | `7` | `8` | `9` |

Pour accéder à une case, nous utilisons `grille[ligne][colonne]`.

```python
grille = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
print(grille[0][0])  # 1
print(grille[1][2])  # 6
grille[2][1] = 80
print(grille[2])     # [7, 80, 9]
```

:::reminder 📌 Deux indices, deux étapes

Dans `grille[1][2]` :

- `grille[1]` récupère la :b[deuxième ligne] : `[4, 5, 6]` ;
- le second `[2]` récupère la :b[troisième valeur] de cette ligne : `6`.

:s[On écrit d'abord l'indice de la ligne, puis celui de la colonne.]

:::

### 🧪 Exercice 11 — Lire une case

Écris la fonction `lire_case(grille, ligne, colonne)` qui renvoie la valeur contenue à l'emplacement indiqué.

On suppose que les indices sont valides.

```python:ex-tableaux-case
def lire_case(grille, ligne, colonne):
    """Renvoie la valeur située à une ligne et une colonne."""
    # Complète avec les deux indices.
    pass

plateau = [[1, 2, 3], [4, 5, 6]]
print(lire_case(plateau, 1, 2))
```

```python-test:ex-tableaux-case
grille = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
assert lire_case(grille, 0, 0) == 1, "Première ligne, première colonne : 1."
assert lire_case(grille, 1, 2) == 6, "Deuxième ligne, troisième colonne : 6."
assert lire_case(grille, 2, 1) == 8, "Troisième ligne, deuxième colonne : 8."
print("✅ Les coordonnées désignent les bonnes cases !")
```

:::collapsible 💡 Indice 1 — Récupérer une ligne

`grille[ligne]` désigne déjà un tableau. Comment récupérer une valeur dans ce tableau ?

:::

:::collapsible 🔍 Indice 2 — Double indexation

Utilise `return grille[ligne][colonne]`.

:::

### Parcourir toutes les cases d'une grille

Nous pouvons utiliser :b[deux boucles imbriquées] : une pour les lignes et une pour les colonnes.

```python
grille = [[1, 2, 3], [4, 5, 6]]
for i in range(len(grille)):
    for j in range(len(grille[i])):
        print("Ligne", i, "colonne", j, ":", grille[i][j])
```

La boucle extérieure choisit la ligne `i`. Pour chaque ligne, la boucle intérieure parcourt ses colonnes `j`.

:::warning ⚠️ Construire une grille : attention aux lignes partagées

Cette écriture peut provoquer une erreur difficile à repérer :

```python
mauvaise_grille = [[0] * 3] * 2
mauvaise_grille[0][0] = 1
print(mauvaise_grille)  # [[1, 0, 0], [1, 0, 0]]
```

Les deux lignes font référence au :r[même tableau]. Modifier une ligne modifie donc l'autre !

Pour créer des :g[lignes indépendantes], nous utilisons une compréhension :

```python
bonne_grille = [[0] * 3 for i in range(2)]
bonne_grille[0][0] = 1
print(bonne_grille)  # [[1, 0, 0], [0, 0, 0]]
```

:::

### 🧪 Exercice 12 — Construire une grille vide

Écris `creer_grille(nb_lignes, nb_colonnes)` qui renvoie un tableau à deux dimensions contenant uniquement des `0`, avec :b[`nb_lignes` lignes] et :b[`nb_colonnes` colonnes].

Les lignes doivent être :g[indépendantes les unes des autres]. Les dimensions sont positives ou nulles.

```python:ex-tableaux-grille
def creer_grille(nb_lignes, nb_colonnes):
    """Crée une grille de zéros dont les lignes sont indépendantes."""
    # Utilise une compréhension ou une boucle pour créer les lignes.
    pass

plateau = creer_grille(2, 3)
print(plateau)
```

```python-test:ex-tableaux-grille
assert creer_grille(2, 3) == [[0, 0, 0], [0, 0, 0]], "Deux lignes de trois zéros sont attendues."
assert creer_grille(1, 2) == [[0, 0]], "Une ligne de deux colonnes est attendue."
assert creer_grille(0, 3) == [], "Une grille sans ligne est vide."
assert creer_grille(2, 0) == [[], []], "Chaque ligne peut être vide."
g = creer_grille(2, 3)
g[0][0] = 1
assert g == [[1, 0, 0], [0, 0, 0]], "Les lignes doivent être indépendantes."
print("✅ La grille est correctement créée, sans partage accidentel !")
```

:::collapsible 💡 Indice 1 — Créer une seule ligne

L'expression `[0] * nb_colonnes` produit une ligne contenant le bon nombre de zéros.

:::

:::collapsible 🔍 Indice 2 — Recommencer pour chaque ligne

Tu peux utiliser `[[0] * nb_colonnes for i in range(nb_lignes)]`. Cette expression crée :b[une nouvelle ligne] à chaque répétition.

:::

## 8. Défi final — Analyser un plateau de jeu

Dans un jeu, un plateau est représenté par un tableau à deux dimensions. Chaque case contient un entier :

- `0` : case vide ;
- `1` : pièce du joueur 1 ;
- `2` : pièce du joueur 2.

```python
plateau = [
    [1, 0, 2, 1],
    [0, 1, 1, 0],
    [2, 0, 0, 1]
]
```

Tu dois créer une fonction `compter_pieces(plateau, joueur)` qui :g[renvoie le nombre de cases] contenant la valeur `joueur` (soit `1`, soit `2`).

:::note 🎯 Travail demandé

Utilise :b[deux boucles imbriquées], une :b[condition] et un :b[compteur].

La solution doit fonctionner pour un tableau avec un nombre de lignes et de colonnes variable, y compris un plateau vide.

:::

```python:defi-tableaux-plateau
def compter_pieces(plateau, joueur):
    """Compte les cases contenant le numéro du joueur.

    Paramètres :
        plateau (list[list[int]]) : grille de jeu.
        joueur (int) : numéro du joueur (1 ou 2).

    Renvoie :
        int : nombre de pièces du joueur.
    """
    # Parcours les cases et compte les pièces correspondantes.
    pass

plateau = [[1, 0, 2, 1], [0, 1, 1, 0], [2, 0, 0, 1]]
print(compter_pieces(plateau, 1))
```

```python-test:defi-tableaux-plateau
p = [[1, 0, 2, 1], [0, 1, 1, 0], [2, 0, 0, 1]]
assert compter_pieces(p, 1) == 5, "Le joueur 1 possède 5 pièces."
assert compter_pieces(p, 2) == 2, "Le joueur 2 possède 2 pièces."
assert compter_pieces([], 1) == 0, "Un plateau vide contient 0 pièce."
assert compter_pieces([[], []], 2) == 0, "Des lignes vides ne contiennent aucune pièce."
assert compter_pieces([[2], [2], [1]], 2) == 2, "Le code doit fonctionner avec une seule colonne."
assert compter_pieces([[0, 0], [0, 0]], 1) == 0, "Aucune case ne contient de pièce du joueur 1."
print("✅ Défi réussi : le nombre de pièces est correct !")
```

:::collapsible 💡 Indice 1 — Une case après l'autre

Utilise `for i in range(len(plateau)):` pour parcourir les lignes. À l'intérieur, parcours les colonnes de la ligne `i`.

:::

:::collapsible 🔍 Indice 2 — Compter les cases cherchées

Pour chaque `plateau[i][j]`, teste si sa valeur est égale à `joueur`. Si oui, augmente ton compteur, puis renvoie-le après les boucles.

:::

---

:::success ✅ Bilan — Je sais faire

- Représenter un :b[tableau indexé] par une liste Python comme `[4, 7, 2]`.
- Connaître la :b[longueur] avec `len()` et retrouver les indices de `0` à `len(tab) - 1`.
- :b[Lire] ou :b[modifier] une case avec `tab[i]`.
- Parcourir les valeurs avec `for valeur in tab` et les indices avec `for i in range(len(tab))`.
- Utiliser une boucle et une condition pour :b[calculer], :b[compter] ou :b[rechercher].
- Construire un tableau progressivement ou :b[par compréhension].
- Distinguer une :b[copie indépendante] d'une seconde variable désignant le même tableau.
- Manipuler une grille avec `grille[i][j]` et créer des lignes indépendantes.

:::

:::reminder ⏭️ Pour la suite

Les tableaux permettent déjà de représenter de nombreuses données. Nous approfondirons plus tard d'autres structures (tuples, dictionnaires...) ainsi que des algorithmes de recherche et de tri.

Pour l'instant, retiens surtout les :b[indices], la distinction :b[lecture / modification] et les deux façons de parcourir un tableau.

:::
