<div class="lesson-hero">
  <span class="eyebrow">PREMIÈRE NSI · PROGRAMMATION PYTHON</span>
  <h1>🔁 Les boucles en Python</h1>
  <p>Répéter un bloc d'instructions, utiliser un compteur avec <code>for</code> et <code>range()</code>, parcourir des chaînes de caractères et découvrir les répétitions conditionnelles avec <code>while</code>.</p>
</div>

:::info Attendus du Bulletin officiel — Première NSI
Choisir entre un parcours borné et une boucle commandée par une condition. Suivre la valeur des variables pour expliquer ce que produit chaque itération. [Programme de Première NSI](https://www.education.gouv.fr/bo/19/Special1/MENE1901633A.htm)
:::

:::note 🎯 Objectifs de la séance

À la fin de ce chapitre, je suis capable de :

- expliquer l'intérêt de :b[répéter un bloc d'instructions] sans recopier le code ;
- utiliser une boucle `for` avec `range()` ;
- comprendre le rôle de la variable `i` et prévoir ses valeurs successives ;
- parcourir une :b[chaîne de caractères] directement ou grâce à ses indices ;
- utiliser `range(debut, fin, pas)` et repérer les bornes incluses ou exclues ;
- créer un :b[compteur] ou un :b[accumulateur] ;
- utiliser une boucle `while` et identifier sa condition de poursuite ;
- éviter les boucles infinies et choisir entre `for` et `while` ;
- combiner une boucle avec une condition et une fonction.

:::

:::reminder 🌱 Avant de commencer

Ce chapitre réutilise les :b[comparaisons], les :b[booléens] et les instructions `if` / `else`. Si tu as besoin d'un rappel, consulte le [TD « Les conditions »](https://github.com/TheoWillem/OnlineNoteBookNSI/blob/master/cours/conditions.md) ou ouvre **Les conditions** depuis le catalogue du notebook pour refaire les exercices interactifs.

:s[Avant d'exécuter un exemple, essaie de prévoir combien de fois le bloc sera exécuté et quelles seront les valeurs des variables.]

:::

## 1. Pourquoi utiliser des boucles ?

Imaginons que nous voulions afficher cinq fois le message `"Bonjour !"` :

```python
print("Bonjour !")
print("Bonjour !")
print("Bonjour !")
print("Bonjour !")
print("Bonjour !")
```

Ce programme fonctionne, mais il pose un problème : :r[nous avons recopié cinq fois la même instruction]. Et si nous souhaitions l'exécuter 100 fois ? Ou un nombre de fois différent selon la situation ?

Une :b[**boucle**] permet de :g[répéter un bloc d'instructions] sans avoir à le réécrire. Les instructions à répéter forment le :b[**corps de la boucle**].

```python
for i in range(5):
    print("Bonjour !")
```

Ce programme affiche exactement le même résultat que le précédent. Pourtant, l'instruction `print` n'apparaît qu'une seule fois dans le code.

:::reminder À retenir

:s[Une boucle répète l'exécution d'un bloc de code.] L'indentation indique quelles instructions appartiennent au bloc répété.

Il existe deux boucles que nous allons utiliser :

- :b[`for`] : lorsque les répétitions sont définies par une suite de valeurs, par exemple cinq répétitions avec `range(5)` ;
- :b[`while`] : tant qu'une condition reste vraie.

:::

## 2. Répéter un nombre déterminé de fois : `for`

La boucle `for` est particulièrement pratique lorsque nous connaissons :b[le nombre de répétitions] à effectuer.

### La syntaxe de `for`

```python
for i in range(3):
    print("Je m'entraîne à programmer.")

print("Fin de la boucle.")
```

Analysons cette boucle :

| Élément | Rôle |
|:---:|---|
| `for` | Commence une boucle. |
| `i` | Variable qui prend successivement les valeurs fournies par `range()`. |
| `in` | Relie la variable à la suite de valeurs parcourues. |
| `range(3)` | Fournit les trois entiers `0`, `1` et `2`. |
| `:` | Annonce le début du bloc à répéter. |
| Indentation | Délimite les instructions répétées. |

Le `print` indenté s'exécute :b[trois fois]. Le dernier `print`, non indenté, s'exécute :b[une seule fois], après la boucle.

:::warning ⚠️ Une erreur fréquente

Le nombre donné à `range()` n'est :r[pas la dernière valeur de `i`]. Avec `range(3)`, `i` prend les valeurs `0`, `1` et `2` : il y a trois répétitions, mais la valeur `3` n'est jamais utilisée.

:::

### 🧪 Exercice 1 — Répéter un message

Complète la fonction `repeter_bonjour(n)` pour qu'elle :b[affiche exactement `n` fois] le message `"Bonjour !"` en utilisant une boucle `for`.

```python:ex-boucles-bonjour
def repeter_bonjour(n):
    """Affiche n fois le message Bonjour !"""
    # Utilise for et range(n).
    pass

repeter_bonjour(3)
```

```python-test:ex-boucles-bonjour
import io
from contextlib import redirect_stdout

for n in (0, 1, 3, 5):
    sortie = io.StringIO()
    with redirect_stdout(sortie):
        repeter_bonjour(n)
    lignes = sortie.getvalue().splitlines()
    assert lignes == ["Bonjour !"] * n, f"Pour n={n}, il faut exactement {n} affichage(s)."
print("✅ La répétition fonctionne, y compris lorsque n vaut 0 !")
```

:::collapsible 💡 Indice 1 — Combien de répétitions ?

Pour répéter un bloc `n` fois, utilise `range(n)`.

:::

:::collapsible 🔍 Indice 2 — Placer l'affichage

Écris `for i in range(n):`, puis place `print("Bonjour !")` dans le bloc indenté.

:::

## 3. À quoi sert la variable `i` ?

Dans une boucle `for`, :b[`i` prend une nouvelle valeur à chaque passage] dans le corps de la boucle. Nous pouvons utiliser cette valeur dans nos instructions.

```python
for i in range(5):
    print("Valeur de i :", i)
```

Le programme affiche les valeurs `0`, `1`, `2`, `3`, puis `4`.

| Tour de boucle | Valeur de `i` | Affichage |
|:---:|:---:|---|
| 1 | `0` | `Valeur de i : 0` |
| 2 | `1` | `Valeur de i : 1` |
| 3 | `2` | `Valeur de i : 2` |
| 4 | `3` | `Valeur de i : 3` |
| 5 | `4` | `Valeur de i : 4` |

Le nom `i` est une :b[convention] utilisée pour représenter un indice ou un compteur. Ce n'est pas un mot-clé réservé : Python accepte aussi `tour`, `compteur` ou un autre nom explicite.

```python
for tour in range(3):
    print("Tour numéro", tour)
```

:s[La variable d'une boucle `for` avec `range()` reçoit automatiquement la valeur suivante à chaque répétition.] Nous n'avons pas besoin de l'incrémenter nous-mêmes.

:::info 💡 Pourquoi commencer à zéro ?

En informatique, on commence fréquemment à compter à partir de `0`, notamment pour désigner la position d'un élément. C'est pourquoi `range(n)` produit les entiers de `0` à `n - 1`.

Si nous voulons afficher `1`, `2`, `3` plutôt que `0`, `1`, `2`, nous pouvons utiliser `i + 1` ou choisir un intervalle qui commence à `1`.

:::

### 🧪 Exercice 2 — Numéroter les tours

Complète `afficher_tours(n)` pour afficher les messages `"Tour 1"`, `"Tour 2"`, …, `"Tour n"` sur des lignes distinctes.

Pour cet exercice, utilise :b[`for i in range(n)`] et la valeur de `i` ; ne modifie pas la valeur de `i` dans le corps de la boucle.

```python:ex-boucles-tours
def afficher_tours(n):
    """Affiche les numéros des tours de 1 à n."""
    # Utilise la variable i pour numéroter les tours.
    pass

afficher_tours(4)
```

```python-test:ex-boucles-tours
import io
from contextlib import redirect_stdout

for n in (0, 1, 4, 7):
    sortie = io.StringIO()
    with redirect_stdout(sortie):
        afficher_tours(n)
    attendu = [f"Tour {numero}" for numero in range(1, n + 1)]
    assert sortie.getvalue().splitlines() == attendu, f"La numérotation des {n} tours est incorrecte."
print("✅ Les tours sont numérotés correctement !")
```

:::collapsible 💡 Indice 1 — La première valeur de `i`

Dans `range(n)`, `i` commence à `0`. Pourtant, le premier message doit être `"Tour 1"`.

:::

:::collapsible 🔍 Indice 2 — Décaler l'affichage

Tu peux afficher `i + 1` sans changer la valeur de `i` : `print("Tour", i + 1)`.

:::

## 4. Choisir les valeurs avec `range()`

Jusqu'ici, nous avons utilisé `range(n)` pour obtenir les entiers de `0` à `n - 1`. Mais il est aussi possible de choisir le :b[début], la :b[fin] et le :b[pas] (l'écart entre deux valeurs).

| Syntaxe | Valeurs successives |
|---|---|
| `range(5)` | `0`, `1`, `2`, `3`, `4` |
| `range(2, 6)` | `2`, `3`, `4`, `5` |
| `range(1, 10, 2)` | `1`, `3`, `5`, `7`, `9` |
| `range(10, 4, -2)` | `10`, `8`, `6` |

### Commencer ailleurs qu'à zéro

```python
for i in range(1, 6):
    print(i)
```

Ici, `i` prend les valeurs `1`, `2`, `3`, `4` et `5`.

:::reminder À retenir — La borne de fin est exclue

:s[`range(debut, fin)` commence à `debut`, mais n'atteint pas `fin`.] Dans `range(1, 6)`, la valeur `6` est exclue.

Pour inclure un entier `n` dans une boucle croissante avec un pas de 1, on peut donc écrire `range(1, n + 1)`.

:::

### 🧪 Exercice 3 — Additionner les nombres de 1 à `n`

Complète la fonction `somme_entiers(n)` qui :g[renvoie] la somme `1 + 2 + ... + n`. On suppose que `n` est un entier positif ou nul.

Par exemple, `somme_entiers(4)` doit renvoyer `10`.

```python:ex-boucles-somme-1-n
def somme_entiers(n):
    """Renvoie la somme des entiers de 1 à n inclus."""
    total = 0
    # Parcours les valeurs de 1 à n et ajoute-les à total.
    return total

print(somme_entiers(4))
```

```python-test:ex-boucles-somme-1-n
assert somme_entiers(0) == 0, "Pour n=0, la somme doit être nulle."
assert somme_entiers(1) == 1, "Pour n=1, la somme doit valoir 1."
assert somme_entiers(4) == 10, "1 + 2 + 3 + 4 vaut 10."
assert somme_entiers(10) == 55, "La somme de 1 à 10 vaut 55."
print("✅ La somme est correcte, bornes incluses !")
```

:::collapsible 💡 Indice 1 — Ne pas oublier la dernière valeur

Si tu écris `range(1, n)`, la valeur `n` sera exclue.

:::

:::collapsible 🔍 Indice 2 — Ajouter à chaque tour

Utilise `for i in range(1, n + 1):`, puis `total = total + i` à l'intérieur de la boucle.

:::

### Utiliser un pas différent de 1

Le troisième argument de `range(debut, fin, pas)` permet de choisir de combien la variable évolue entre deux tours.

```python
for i in range(0, 11, 2):
    print(i)
```

Le programme affiche `0`, `2`, `4`, `6`, `8`, `10` : le pas vaut `2`.

Le pas peut aussi être :b[négatif], afin d'aller dans l'autre sens.

```python
for i in range(5, 0, -1):
    print(i)

print("Décollage !")
```

La boucle affiche `5`, `4`, `3`, `2`, `1`, puis le message final. La valeur `0` est toujours exclue.

:::warning ⚠️ Attention au sens du parcours

Avec un pas positif, on va des petites valeurs vers les grandes ; avec un pas négatif, on descend.

`range(5, 0)` ne produit aucune valeur : avec le pas par défaut `+1`, on ne peut pas descendre de `5` vers `0`.

Un pas égal à `0` est interdit : Python déclenche une `ValueError`.

:::

### 🧪 Exercice 4 — Les multiples de trois

Complète la fonction `somme_multiples_trois(n)` qui :g[renvoie la somme] des multiples de `3` compris entre `0` et `n` :b[inclus]. On suppose que `n >= 0`.

Par exemple, pour `n = 10`, les multiples retenus sont `0`, `3`, `6` et `9`. La fonction renvoie donc `18`.

```python:ex-boucles-multiples
def somme_multiples_trois(n):
    """Renvoie la somme des multiples de 3 entre 0 et n inclus."""
    total = 0
    # Utilise un range avec un pas de 3.
    return total

print(somme_multiples_trois(10))
```

```python-test:ex-boucles-multiples
assert somme_multiples_trois(0) == 0, "0 est un multiple de 3."
assert somme_multiples_trois(2) == 0, "Aucun multiple strictement positif n'est inférieur ou égal à 2."
assert somme_multiples_trois(3) == 3, "La valeur 3 doit être incluse."
assert somme_multiples_trois(10) == 18, "0 + 3 + 6 + 9 vaut 18."
assert somme_multiples_trois(12) == 30, "12 doit être inclus."
print("✅ Les multiples de trois sont correctement pris en compte !")
```

:::collapsible 💡 Indice 1 — Avancer de trois en trois

`range(0, ..., 3)` génère directement des multiples de `3`.

:::

:::collapsible 🔍 Indice 2 — Inclure `n` lorsqu'il est multiple de 3

Utilise `range(0, n + 1, 3)`, puis ajoute chaque `i` à `total`.

:::

### 🧪 Exercice 5 — Compte à rebours

Complète `compte_a_rebours(n)` pour afficher `n`, `n - 1`, …, `1`, puis `"Décollage !"` sur la dernière ligne. On suppose que `n >= 0`.

```python:ex-boucles-rebours
def compte_a_rebours(n):
    """Affiche un compte à rebours puis Décollage !"""
    # Utilise un pas négatif.
    pass

compte_a_rebours(4)
```

```python-test:ex-boucles-rebours
import io
from contextlib import redirect_stdout

for n in (0, 1, 4, 6):
    sortie = io.StringIO()
    with redirect_stdout(sortie):
        compte_a_rebours(n)
    attendu = [str(x) for x in range(n, 0, -1)] + ["Décollage !"]
    assert sortie.getvalue().splitlines() == attendu, f"Le compte à rebours à partir de {n} est incorrect."
print("✅ Le compte à rebours fonctionne !")
```

:::collapsible 💡 Indice 1 — L'ordre des valeurs

Commence à `n`, termine juste avant `0` et descends avec un pas de `-1`.

:::

:::collapsible 🔍 Indice 2 — Après la boucle

Utilise `for i in range(n, 0, -1):` pour afficher chaque `i`. Le message `"Décollage !"` doit être en dehors de la boucle.

:::

## 5. Parcourir une chaîne de caractères avec `for`

Jusqu'ici, nous avons utilisé `for` avec `range()` pour répéter des instructions en faisant varier un entier. Il est également possible de :b[parcourir les caractères d'une chaîne de caractères], un à un.

Une chaîne de caractères est une suite de caractères : des lettres, des chiffres, des espaces ou des signes de ponctuation. Par exemple, `"NSI !"` contient :b[5 caractères], dont un espace.

### Parcourir directement les caractères

```python
mot = "Python"

for caractere in mot:
    print(caractere)
```

À chaque passage, la variable `caractere` prend la valeur d'un :b[caractère différent de la chaîne], dans l'ordre. Le programme affiche donc `P`, `y`, `t`, `h`, `o`, puis `n` (un caractère par ligne).

:s[La variable de boucle contient ici directement le caractère], et non un numéro de position. Elle peut porter le nom `caractere`, `lettre` ou un autre nom adapté.

:::info 💡 Deux utilisations possibles de `for`

- `for i in range(4):` : :b[`i` reçoit des nombres] (`0`, `1`, `2`, `3`).
- `for lettre in "NSI":` : :b[`lettre` reçoit des caractères] (`"N"`, `"S"`, `"I"`).

Dans les deux cas, le bloc indenté est exécuté une fois pour chaque valeur fournie.

:::

### 🧪 Exercice 6 — Compter un caractère

Crée la fonction `compter_caractere(texte, cible)` qui :g[renvoie le nombre d'apparitions] du caractère `cible` dans la chaîne `texte`.

Par exemple, `compter_caractere("banane", "a")` renvoie `2`. On suppose que `cible` est une chaîne contenant exactement un caractère. Pour cet exercice, les majuscules et les minuscules sont considérées comme différentes.

Utilise :b[le parcours direct des caractères] et un compteur.

```python:ex-boucles-caractere
def compter_caractere(texte, cible):
    """Renvoie le nombre d'apparitions de cible dans texte."""
    compteur = 0
    # Parcours les caractères de texte et compare-les à cible.
    return compteur

print(compter_caractere("banane", "a"))
```

```python-test:ex-boucles-caractere
assert compter_caractere("banane", "a") == 2, "Il y a deux lettres a dans banane."
assert compter_caractere("bonjour", "o") == 2, "Il y a deux lettres o dans bonjour."
assert compter_caractere("Python", "p") == 0, "Une majuscule et une minuscule sont différentes."
assert compter_caractere("a a", " ") == 1, "Un espace est aussi un caractère."
assert compter_caractere("", "a") == 0, "Une chaîne vide ne contient aucun caractère."
print("✅ Le comptage des caractères est correct !")
```

:::collapsible 💡 Indice 1 — Examiner chaque caractère

Une boucle `for lettre in texte:` permet de récupérer successivement tous les caractères de `texte`.

:::

:::collapsible 🔍 Indice 2 — Combiner boucle et condition

Dans la boucle, teste `if lettre == cible:`. Augmente `compteur` de `1` seulement lorsque le test est vrai.

:::

### Parcourir les positions des caractères avec `range()`

Il est aussi possible de parcourir une chaîne à l'aide de la :b[position] de chaque caractère, appelée :b[indice]. Le premier caractère se trouve à l'indice `0`.

- `len(texte)` renvoie :b[le nombre de caractères] de `texte` ;
- `texte[i]` permet de :b[récupérer le caractère] à l'indice `i`.

```python
mot = "NSI"
print(len(mot))  # 3
print(mot[0])    # N
print(mot[2])    # I

for i in range(len(mot)):
    print("Indice :", i, "Caractère :", mot[i])
```

| Valeur de `i` | Caractère `mot[i]` |
|:---:|:---:|
| `0` | `"N"` |
| `1` | `"S"` |
| `2` | `"I"` |

Ici, `len(mot)` vaut `3`. La boucle utilise donc `range(3)` : les indices valides sont `0`, `1` et `2`, mais :r[pas `3`]. Essayer de lire `mot[3]` provoque une `IndexError`.

:::reminder À retenir

- :s[Si tu as seulement besoin des caractères, utilise `for caractere in texte:`.]
- :s[Si tu as besoin de leurs positions, utilise `for i in range(len(texte)):` et `texte[i]`.]

Une chaîne vide (`""`) ne contient aucun caractère : :b[les deux boucles effectuent alors zéro tour].

:::

### 🧪 Exercice 7 — Afficher les caractères et leurs indices

Complète `afficher_indices(texte)` pour afficher, sur chaque ligne, :b[la position suivie du caractère] correspondant, en utilisant `range(len(texte))`.

Par exemple, avec `"NSI"`, le programme doit afficher :

```text
0 : N
1 : S
2 : I
```

```python:ex-boucles-indices-texte
def afficher_indices(texte):
    """Affiche chaque indice et le caractère correspondant."""
    # Utilise range(len(texte)) puis texte[i].
    pass

afficher_indices("NSI")
```

```python-test:ex-boucles-indices-texte
import io
from contextlib import redirect_stdout

for texte in ("NSI", "A", "", "a b"):
    sortie = io.StringIO()
    with redirect_stdout(sortie):
        afficher_indices(texte)
    attendu = [f"{i} : {texte[i]}" for i in range(len(texte))]
    assert sortie.getvalue().splitlines() == attendu, f"Affichage des indices incorrect pour {texte!r}."
print("✅ Les caractères et leurs indices sont corrects !")
```

:::collapsible 💡 Indice 1 — Trouver les indices

`range(len(texte))` produit les indices de `0` à `len(texte) - 1`.

:::

:::collapsible 🔍 Indice 2 — Lire le caractère d'indice `i`

Dans la boucle, utilise `print(i, ":", texte[i])` pour obtenir le format demandé.

:::

:::warning ⚠️ On n'étudie pas encore les autres collections

Le parcours d'une chaîne de caractères est un premier exemple de `for` sans `range()`. Nous verrons plus tard les :b[listes] et les autres collections, ainsi que leur parcours.

:::

## 6. Compteur et accumulateur

Deux usages fréquents des boucles consistent à :b[compter des événements] ou à :b[calculer progressivement un total].

### Le compteur

Un compteur contient :b[le nombre de fois] qu'un événement se produit. On l'initialise souvent à `0`, puis on lui ajoute `1` lorsque l'événement survient.

```python
compteur = 0
for i in range(5):
    compteur = compteur + 1
    print("Tour", i, "→ compteur =", compteur)
```

Après la boucle, `compteur` vaut `5`.

### L'accumulateur

Un accumulateur contient :b[un résultat construit petit à petit]. Par exemple, nous pouvons ajouter plusieurs nombres à la variable `total`.

```python
total = 0
for i in range(1, 5):
    total = total + i

print(total)  # 10
```

Nous pouvons écrire `total += i` à la place de `total = total + i`. De même, `compteur += 1` signifie `compteur = compteur + 1`.

:::reminder Compteur ou accumulateur ?

- :b[Compteur] : « Combien de fois cela s'est-il produit ? »
- :b[Accumulateur] : « Quel résultat a-t-on construit au fil des tours ? »

Dans les deux cas, il faut :s[initialiser la variable avant la boucle].

:::

### 🧪 Exercice 8 — Compter les nombres pairs

Crée une fonction `compter_pairs(n)` qui renvoie le :b[nombre d'entiers pairs] entre `1` et `n` inclus. On suppose que `n >= 0`.

Rappel : un nombre est pair si le reste de sa division par `2` vaut `0`. Tu peux donc utiliser `if i % 2 == 0:` dans la boucle.

```python:ex-boucles-pairs
def compter_pairs(n):
    """Renvoie le nombre d'entiers pairs entre 1 et n inclus."""
    compteur = 0
    # Parcours les entiers de 1 à n.
    # Ajoute 1 au compteur seulement si l'entier est pair.
    return compteur

print(compter_pairs(9))
```

```python-test:ex-boucles-pairs
assert compter_pairs(0) == 0, "Il n'y a aucun entier entre 1 et 0."
assert compter_pairs(1) == 0, "1 est impair."
assert compter_pairs(2) == 1, "Seul 2 est pair entre 1 et 2."
assert compter_pairs(9) == 4, "Les pairs sont 2, 4, 6 et 8."
assert compter_pairs(10) == 5, "10 doit être inclus."
print("✅ Le compteur est correct !")
```

:::collapsible 💡 Indice 1 — Ne pas tout compter

La boucle peut parcourir tous les entiers, mais le compteur ne doit augmenter :b[que lorsque le nombre est pair].

:::

:::collapsible 🔍 Indice 2 — Associer `for` et `if`

Utilise `for i in range(1, n + 1):`, puis, dans la boucle, un `if` qui teste `i % 2 == 0` et exécute `compteur += 1`.

:::

## 7. Répéter tant qu'une condition est vraie : `while`

Parfois, :b[nous ne connaissons pas à l'avance le nombre de répétitions]. Par exemple, nous voulons continuer à ajouter des points jusqu'à atteindre un objectif.

Dans ce cas, la boucle `while` (« tant que ») est adaptée.

### La syntaxe de `while`

```python
points = 0
while points < 10:
    points += 3
    print("Points :", points)

print("Objectif atteint !")
```

Au début de chaque tour, Python évalue la condition `points < 10` :

1. Si elle vaut :g[`True`], il exécute le corps de la boucle.
2. Il revient ensuite :b[tester la condition].
3. Lorsque la condition vaut :r[`False`], il sort de la boucle et poursuit le programme.

| Test avant le tour | Valeur de `points` | `points < 10` | Action |
|:---:|:---:|:---:|---|
| 1 | `0` | :g[`True`] | Ajouter `3`, donc `points = 3` |
| 2 | `3` | :g[`True`] | Ajouter `3`, donc `points = 6` |
| 3 | `6` | :g[`True`] | Ajouter `3`, donc `points = 9` |
| 4 | `9` | :g[`True`] | Ajouter `3`, donc `points = 12` |
| 5 | `12` | :r[`False`] | Sortir de la boucle |

Remarque que le programme peut :b[dépasser l'objectif] : avec des ajouts de 3, il passe de `9` à `12`. Il s'arrête dès que la condition est devenue fausse.

:::info 📘 Lien avec le cours sur les conditions

Une condition de boucle `while` est une :b[expression booléenne], comme dans un `if`. On peut utiliser `<`, `<=`, `>=`, `==`, `!=`, `and`, `or` ou `not`.

Pour revoir ces opérateurs, consulte le [TD « Les conditions »](https://github.com/TheoWillem/OnlineNoteBookNSI/blob/master/cours/conditions.md), ou ouvre **Les conditions** dans le catalogue du notebook.

:::

### Une boucle `while` peut s'exécuter zéro fois

```python
age = 18
while age < 18:
    age += 1
    print("Encore mineur")

print("Fin")
```

La condition `age < 18` est fausse dès le début : le corps de la boucle n'est donc jamais exécuté.

:::reminder À retenir

:s[La condition d'une boucle `while` est vérifiée avant chaque tour.] Si elle est déjà fausse au départ, le bloc n'est pas exécuté.

:::

### 🧪 Exercice 9 — Compter avec `while`

Complète `compter_jusqua(n)` pour afficher les entiers de `1` à `n` inclus, un par ligne, :b[en utilisant `while`]. On suppose que `n >= 0`.

```python:ex-boucles-while-compter
def compter_jusqua(n):
    """Affiche les entiers de 1 à n avec while."""
    i = 1
    # Répète tant que i n'a pas dépassé n.
    # N'oublie pas de faire évoluer i.
    pass

compter_jusqua(4)
```

```python-test:ex-boucles-while-compter
import io
from contextlib import redirect_stdout

for n in (0, 1, 4, 7):
    sortie = io.StringIO()
    with redirect_stdout(sortie):
        compter_jusqua(n)
    attendu = [str(numero) for numero in range(1, n + 1)]
    assert sortie.getvalue().splitlines() == attendu, f"L'affichage de 1 à {n} est incorrect."
print("✅ La boucle while s'arrête au bon moment !")
```

:::collapsible 💡 Indice 1 — La condition d'arrêt

Pour afficher jusqu'à `n` :b[inclus], la condition peut être `i <= n`.

:::

:::collapsible 🔍 Indice 2 — Faire progresser `i`

Écris `while i <= n:`, affiche `i`, puis ajoute `1` à `i` avant de recommencer le test.

:::

## 8. Éviter les boucles infinies

Avec `for i in range(n)`, Python fournit les valeurs successives de `i`. Mais dans une boucle `while`, :b[nous devons nous assurer que la condition finira par devenir fausse].

Voici un exemple :r[incorrect], présenté pour l'analyser. :r[Ne l'exécute pas tel quel] :

```text
compteur = 0
while compteur < 5:
    print(compteur)
```

Dans ce code, `compteur` reste toujours égal à `0`. La condition `compteur < 5` reste vraie : la boucle ne s'arrête pas. C'est une :r[**boucle infinie**].

La version correcte fait évoluer le compteur :

```python
compteur = 0
while compteur < 5:
    print(compteur)
    compteur += 1
```

:::warning ⚠️ Vérifier trois éléments avant d'exécuter un `while`

1. :b[Initialisation] : quelle est la valeur de départ ?
2. :b[Condition] : à quel moment la boucle doit-elle s'arrêter ?
3. :b[Évolution] : quelle instruction permet de se rapprocher de cet arrêt ?

Avant d'exécuter une boucle, vérifie que tu sais expliquer :s[pourquoi elle finira par se terminer].

:::

### 🧪 Exercice 10 — Corriger une condition de boucle

La fonction suivante devrait :g[renvoyer la somme des entiers de `1` à `n` inclus] à l'aide d'une boucle `while`.

Elle contient une erreur : sa condition empêche le calcul de se produire pour les valeurs positives de `n`.

```python:ex-boucles-while-correction
def somme_avec_while(n):
    """Renvoie la somme des entiers de 1 à n inclus."""
    i = 1
    total = 0
    while i > n:  # Corrige cette condition.
        total += i
        i += 1
    return total

print(somme_avec_while(4))
```

```python-test:ex-boucles-while-correction
assert somme_avec_while(0) == 0, "Pour n=0, le total doit être nul."
assert somme_avec_while(1) == 1, "Pour n=1, il faut additionner 1."
assert somme_avec_while(4) == 10, "1 + 2 + 3 + 4 vaut 10."
assert somme_avec_while(10) == 55, "La somme des entiers de 1 à 10 vaut 55."
print("✅ La condition de la boucle a été corrigée !")
```

:::collapsible 💡 Indice 1 — Observer le premier test

Au départ, `i` vaut `1`. Pour `n = 4`, la condition `1 > 4` est fausse. La boucle ne démarre donc pas.

:::

:::collapsible 🔍 Indice 2 — La borne incluse

La boucle doit continuer tant que `i` est :b[inférieur ou égal] à `n`. Utilise le bon opérateur de comparaison.

:::

## 9. Quand choisir `for` ou `while` ?

Les deux types de boucles permettent de répéter des instructions. Le bon choix dépend du problème.

| Situation | Boucle généralement la plus adaptée | Pourquoi ? |
|---|:---:|---|
| Répéter un message 10 fois | `for` avec `range(10)` | Le nombre de répétitions est déterminé. |
| Afficher les nombres de 1 à 20 | `for` avec `range(1, 21)` | Les valeurs successives sont connues. |
| Ajouter des points jusqu'à atteindre un objectif | `while` | Le nombre de tours dépend du résultat obtenu. |
| Doubler un nombre jusqu'à dépasser un seuil | `while` | On s'arrête dès que la condition devient fausse. |

:::info 💡 `for` et `while` peuvent parfois résoudre le même problème

Par exemple, un comptage de `0` à `4` est possible avec :

```python
for i in range(5):
    print(i)
```

Mais aussi avec :

```python
i = 0
while i < 5:
    print(i)
    i += 1
```

Les résultats sont identiques. La version `for` est souvent plus simple lorsqu'on connaît les valeurs à parcourir.

:::

### 🧪 Exercice 11 — Doubler jusqu'à atteindre un seuil

Complète `nombre_doublages(depart, objectif)` qui renvoie :b[le nombre de doublages nécessaires] pour que `depart` atteigne ou dépasse `objectif`.

On suppose que `depart` et `objectif` sont des entiers :b[strictement positifs].

Par exemple, avec `depart = 2` et `objectif = 15` : `2 → 4 → 8 → 16`. Il faut donc :g[3 doublages].

```python:ex-boucles-doublages
def nombre_doublages(depart, objectif):
    """Renvoie le nombre de doublages pour atteindre objectif."""
    compteur = 0
    # Tant que depart est inférieur à objectif :
    # - doubler depart ;
    # - augmenter le compteur.
    return compteur

print(nombre_doublages(2, 15))
```

```python-test:ex-boucles-doublages
assert nombre_doublages(2, 15) == 3, "2 → 4 → 8 → 16 : il faut 3 doublages."
assert nombre_doublages(1, 1) == 0, "L'objectif est déjà atteint."
assert nombre_doublages(10, 4) == 0, "Aucune répétition n'est nécessaire."
assert nombre_doublages(1, 17) == 5, "1 → 2 → 4 → 8 → 16 → 32 : 5 doublages."
assert nombre_doublages(3, 12) == 2, "3 → 6 → 12 : 2 doublages."
print("✅ Le nombre de doublages est correct !")
```

:::collapsible 💡 Indice 1 — Une condition qui dépend du résultat

Il faut continuer seulement lorsque `depart < objectif`. Nous ne savons pas toujours combien de fois cette condition sera vraie.

:::

:::collapsible 🔍 Indice 2 — Deux évolutions à chaque tour

Dans un `while depart < objectif:`, écris `depart *= 2` et `compteur += 1`.

:::

## 10. Combiner boucles, fonctions et conditions

Les boucles ne remplacent pas les fonctions et les conditions : :b[elles peuvent fonctionner ensemble].

Par exemple, nous pouvons tester la parité d'un nombre à chaque tour :

```python
for i in range(1, 6):
    if i % 2 == 0:
        print(i, "est pair")
    else:
        print(i, "est impair")
```

L'instruction `if` est :b[imbriquée dans la boucle] : à chaque tour, Python teste la condition pour la nouvelle valeur de `i`.

:::reminder Les niveaux d'indentation

- Le `if` est indenté d'un niveau, car il appartient au `for`.
- Les `print` sont indentés d'un niveau supplémentaire, car ils appartiennent au `if` ou au `else`.

:s[Changer l'indentation change le programme.]

:::

### 🧪 Exercice 12 — Compter les multiples de sept

Complète `compter_multiples_sept(n)` qui renvoie le :b[nombre de multiples de `7`] compris entre `1` et `n` inclus.

Pour cet exercice, utilise une boucle `for` avec un `if`, plutôt qu'un pas de `7`, afin de réinvestir le cours sur les conditions.

```python:ex-boucles-sept
def compter_multiples_sept(n):
    """Compte les multiples de 7 compris entre 1 et n inclus."""
    compteur = 0
    # Parcours les entiers et teste la divisibilité par 7.
    return compteur

print(compter_multiples_sept(30))
```

```python-test:ex-boucles-sept
assert compter_multiples_sept(0) == 0, "Aucun nombre n'est compris entre 1 et 0."
assert compter_multiples_sept(6) == 0, "Il n'y a aucun multiple de 7 avant 7."
assert compter_multiples_sept(7) == 1, "7 doit être pris en compte."
assert compter_multiples_sept(30) == 4, "Les multiples sont 7, 14, 21 et 28."
assert compter_multiples_sept(35) == 5, "35 doit être pris en compte."
print("✅ Le comptage des multiples de sept fonctionne !")
```

:::collapsible 💡 Indice 1 — Rappel sur les multiples

Un entier est multiple de `7` lorsque le reste de sa division par `7` vaut `0`.

:::

:::collapsible 🔍 Indice 2 — Boucle puis condition

Parcours `range(1, n + 1)`. Si `i % 7 == 0`, ajoute `1` à `compteur`.

:::

## 11. Défi final — Une tirelire qui grandit

Tu souhaites atteindre une somme d'argent en ajoutant le :b[même montant chaque mois] dans une tirelire.

Écris la fonction `nombre_mois(somme_depart, versement, objectif)` qui renvoie le :g[nombre de mois nécessaires] pour atteindre ou dépasser l'objectif.

- `somme_depart` : somme initialement disponible ;
- `versement` : somme ajoutée à la fin de chaque mois ;
- `objectif` : montant que l'on souhaite atteindre.

Nous supposons que les montants sont positifs ou nuls et que :b[`versement > 0`].

Exemple : avec `somme_depart = 10`, `versement = 15` et `objectif = 50`, la tirelire contient `25 €` après un mois, `40 €` après deux mois et `55 €` après trois mois. La fonction doit donc renvoyer :g[`3`].

:::note 🎯 Travail demandé

Utilise :b[une boucle `while`], :b[un accumulateur] pour la somme et :b[un compteur] pour les mois.

Pense aussi au cas où la somme de départ atteint déjà l'objectif : la boucle ne doit alors être exécutée :b[aucune fois].

:::

```python:defi-boucles-tirelire
def nombre_mois(somme_depart, versement, objectif):
    """Renvoie le nombre de mois nécessaires pour atteindre l'objectif.

    Paramètres :
        somme_depart (int ou float) : montant initial.
        versement (int ou float) : somme ajoutée chaque mois (> 0).
        objectif (int ou float) : somme à atteindre.

    Renvoie :
        int : nombre de mois nécessaires.
    """
    # Complète la fonction en utilisant while.
    pass

print(nombre_mois(10, 15, 50))
```

```python-test:defi-boucles-tirelire
assert nombre_mois(10, 15, 50) == 3, "10 → 25 → 40 → 55 : 3 mois."
assert nombre_mois(50, 10, 50) == 0, "L'objectif est déjà atteint : 0 mois."
assert nombre_mois(60, 10, 50) == 0, "Une somme supérieure à l'objectif ne nécessite aucun versement."
assert nombre_mois(0, 20, 60) == 3, "0 → 20 → 40 → 60 : 3 mois."
assert nombre_mois(5, 7, 20) == 3, "5 → 12 → 19 → 26 : 3 mois."
print("✅ Défi réussi : le nombre de mois est correct !")
```

:::collapsible 💡 Indice 1 — Formuler la condition

La boucle doit continuer tant que :b[la somme disponible est inférieure à l'objectif].

:::

:::collapsible 🔍 Indice 2 — Mettre à jour deux variables

Initialise `mois = 0`. Dans `while somme_depart < objectif:`, ajoute `versement` à `somme_depart` et ajoute `1` à `mois`. Renvoie ensuite `mois`.

:::

---

:::success ✅ Bilan — Je sais faire

- :b[Répéter] un bloc d'instructions sans dupliquer le code.
- Utiliser `for i in range(n)` et expliquer pourquoi la première valeur de `i` est `0`.
- Écrire `range(debut, fin, pas)` et tenir compte de la borne de fin :b[exclue].
- Réaliser un comptage ou une somme avec un :b[compteur] ou un :b[accumulateur].
- Parcourir une :b[chaîne de caractères], directement avec `for caractere in texte` ou par indice avec `for i in range(len(texte))`.
- Écrire une boucle `while` en identifiant :b[initialisation], :b[condition] et :b[évolution].
- Repérer le risque d'une :r[boucle infinie].
- Choisir entre `for` et `while` en fonction de la situation.
- Combiner une boucle avec une :b[fonction] ou une :b[condition].

:::

:::reminder ⏭️ Dans un prochain chapitre

Nous utiliserons aussi `for` pour :b[parcourir des listes et d’autres collections]. Nous savons désormais parcourir une chaîne de caractères, mais nous approfondirons le parcours des autres types de collections dans un prochain chapitre.

:::
