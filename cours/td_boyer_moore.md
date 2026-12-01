<div class="lesson-hero">
  <span class="eyebrow">TERMINALE NSI · ALGORITHMIQUE</span>
  <h1>🔎 TD — Recherche textuelle : Boyer-Moore</h1>
  <p>Comment retrouver un motif dans un texte sans vérifier chaque position une par une ? Découvrir les décalages de Boyer-Moore, comprendre l'intérêt du prétraitement et programmer une recherche guidée en Python.</p>
</div>

:::info Attendus du Bulletin officiel — Terminale NSI
Étudier la recherche d’un motif avec Boyer-Moore et expliquer l’intérêt de préparer le motif avant la recherche. L’étude du coût ne peut pas être exigée. [Programme de Terminale NSI, rubrique Algorithmique](https://cache.media.education.gouv.fr/file/SPE8_MENJ_25_7_2019/93/3/spe247_annexe_1158933.pdf)
:::

:::note 🎯 Objectifs
- Programmer une recherche qui renvoie la première occurrence d’un motif.
- Construire la table des dernières occurrences et justifier un décalage.
- Programmer une version simplifiée de Boyer-Moore avec la règle du mauvais caractère.
:::

## 1. Chercher un motif dans un texte

Un :b[motif] est une petite chaîne de caractères que l'on souhaite retrouver dans une chaîne plus longue, appelée :b[texte].

```python
texte = "BANANES"
motif = "ANA"
```

Dans cet exemple, le motif `"ANA"` apparaît dans le texte à partir de l':b[indice `1`]. On dit qu'il possède une :b[occurrence] à cet indice.

| Indice dans le texte | `0` | `1` | `2` | `3` | `4` | `5` | `6` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Caractère | `B` | `A` | `N` | `A` | `N` | `E` | `S` |
| Motif | | A | N | A | | | |

Pour ce TD, une fonction de recherche renverra :
- l'indice de la :b[première occurrence] si elle existe ;
- `-1` si le motif n'apparaît pas dans le texte.



### ✍️ Question 1 — Repérer des occurrences

Sans exécuter de code, détermine l'indice de la première occurrence du motif dans chaque texte :

| Texte | Motif | Premier indice (ou `-1`) |
|---|---|---|
| `"INFORMATIQUE"` | `"MAT"` | À compléter |
| `"ABRACADABRA"` | `"BRA"` | À compléter |
| `"ALGORITHME"` | `"PY"` | À compléter |

```reponse:bm-q-occurrences
Écris ici les trois indices et explique brièvement ton raisonnement.
```

:::collapsible 💡 Indice
Lis les colonnes de gauche à droite pour chercher le premier départ possible.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | I | N | F | O | R | M | A | T | I | Q | U | E |

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | A | B | R | A | C | A | D | A | B | R | A |

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | A | L | G | O | R | I | T | H | M | E |
:::

## 2. Une première méthode : la recherche naïve

Aligne `AAB` sous les trois premières lettres de `AAAB` et compare de gauche à droite. Au premier désaccord, avance le motif d’une case et recommence. À quel départ trouves-tu `AAB` ?

| Colonne | 0 | 1 | 2 | 3 |
| --- | :---: | :---: | :---: | :---: |
| Texte | A | A | A | B |
| Premier essai | A | A | B |  |
| Essai suivant |  | A | A | B |

Dans le code, `debut` désigne le départ essayé et `j` l’indice de la lettre du motif à vérifier. On compare donc `motif[j]` à `texte[debut + j]`.

### ✍️ Question 2 — Le problème de cette méthode

On cherche `"ABRA"` dans `"ZZZZZZZZABRA"`.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | Z | Z | Z | Z | Z | Z | Z | Z | A | B | R | A |
| Premier essai | A | B | R | A |  |  |  |  |  |  |  |  |

1. À quels indices la recherche naïve commence-t-elle à essayer d'aligner le motif avant de le trouver ?
2. Quand un caractère `Z` ne correspond pas au motif, est-il utile de tester immédiatement toutes les positions suivantes ?

```reponse:bm-q-naive
Écris ta réponse ici…
```

:::collapsible 💡 Indice
La première occurrence de `"ABRA"` commence à l'indice `8`. La méthode naïve essaie les débuts `0`, `1`, `2`, etc.
:::

### 🧪 Programmer la recherche naïve

Écris `recherche_naive(texte, motif)`. Essaie chaque position de départ dans l'ordre et compare les caractères un à un, de gauche à droite. Renvoie l'indice de la première occurrence, ou `-1` si tous les essais échouent. Par convention, un motif vide se trouve à l'indice `0`, même dans un texte vide.

Pour cet exercice, utilise des boucles et des accès par indice, sans `find`, `index`, recherche avec `in` ni découpage en tranches.

```python:ex-bm-naive
def recherche_naive(texte, motif):
    """Renvoie l'indice de la première occurrence du motif, ou -1."""
    # Essaie les positions où le motif tient entièrement dans le texte.
    # Pour chaque position, compte les caractères successifs qui correspondent.
    pass

print(recherche_naive("AAAB", "AAB"))  # Résultat attendu : 1
```

```python-test:ex-bm-naive
assert recherche_naive("AAAB", "AAB") == 1, "Après un échec partiel, avance le départ d'une seule case."
assert recherche_naive("BANANA", "ANA") == 1, "Renvoie la première des deux occurrences."
assert recherche_naive("CHAT", "AT") == 2, "Essaie aussi la dernière position possible."
assert recherche_naive("CHAT", "CHAT") == 0, "Le motif peut occuper tout le texte."
assert recherche_naive("CHAT", "CHUT") == -1, "Un début commun ne suffit pas."
assert recherche_naive("AB", "ABC") == -1, "Le motif dépasse la longueur du texte."
assert recherche_naive("", "A") == -1, "Un texte vide ne contient aucun caractère."
assert recherche_naive("ABC", "") == 0, "Le motif vide se trouve à l'indice 0."
assert recherche_naive("", "") == 0, "La convention du motif vide vaut aussi pour un texte vide."
print("✅ Recherche naïve correcte !")
```

:::collapsible 💡 Indice 1 — Trouver le dernier départ
Dans un texte de 6 caractères, un motif de 3 caractères peut encore commencer à l'indice 3. Comment généraliser ce dernier indice ? Pense à la borne exclue de `range`.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | B | A | N | A | N | E |
| Dernier départ possible |  |  |  | A | N | E |
:::

:::collapsible 🔍 Indice 2 — Suivre un alignement
À chaque nouveau départ, remets `j` à zéro. Tant qu'il reste une lettre du motif à vérifier, compare `motif[j]` à `texte[debut + j]`. Quelle valeur atteint `j` si toutes les lettres correspondent ?
:::

:::collapsible ✅ Correction
```python-static
def recherche_naive(texte, motif):
    """Renvoie l'indice de la première occurrence, ou -1."""
    if motif == "":
        return 0

    for debut in range(len(texte) - len(motif) + 1):
        j = 0
        while j < len(motif) and texte[debut + j] == motif[j]:
            j += 1
        if j == len(motif):
            return debut
    return -1
```
:::

## 3. L'idée de Boyer-Moore : comparer depuis la droite

La recherche naïve avance d’une case après chaque échec. Pour savoir si l’on peut sauter plusieurs départs, comparons cette fois depuis la **droite**. Avec `ABRA`, on examine les indices `3`, `2`, `1`, puis `0`, jusqu’au premier désaccord. Pour exploiter la lettre rencontrée, il faut savoir où elle apparaît dans le motif.

| Colonne | 0 | 1 | 2 | 3 |
| --- | :---: | :---: | :---: | :---: |
| Motif | A | B | R | A |
| Ordre de comparaison | 4ᵉ | 3ᵉ | 2ᵉ | 1ʳᵉ |

## 4. Prétraiter le motif : mémoriser la dernière occurrence

Avant de lire le texte, on prépare un dictionnaire qui associe à chaque lettre du motif son dernier indice. Voici les indices de `ABRA` :

| Indice | `0` | `1` | `2` | `3` |
|:---:|:---:|:---:|:---:|:---:|
| Caractère | `A` | `B` | `R` | `A` |

Le caractère `A` apparaît deux fois : aux indices `0` et `3`. On mémorise :b[`3`] parce qu'il s'agit de sa dernière occurrence.

Le dictionnaire obtenu est donc :
```python
{"A": 3, "B": 1, "R": 2}
```

La table contient uniquement les lettres du motif. Pour une lettre absente comme `Z`, `dernier.get("Z", -1)` renvoie `-1`, qui signifie « aucun indice trouvé ». Nous utiliserons cette valeur pour calculer le saut.

### ✍️ Question 3 — Construire une table à la main

Construis la table des dernières occurrences du motif :b[`"BANANE"`]. Attention : certaines lettres apparaissent plusieurs fois.

| Caractère | `B` | `A` | `N` | `E` |
|:---:|:---:|:---:|:---:|:---:|
| Dernier indice | ? | ? | ? | ? |

```reponse:bm-q-table
Écris les quatre indices, puis le dictionnaire Python correspondant.
```

:::collapsible 💡 Indice
Pour chaque lettre, conserve le plus grand indice.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Motif | B | A | N | A | N | E |
:::

### 🧪 Exercice 1 — Programmer le prétraitement

Écris la fonction `derniere_occurrence(motif)` qui construit et :g[renvoie le dictionnaire] des derniers indices de chaque caractère du motif.

Parcours le motif :b[de gauche à droite] avec une boucle. À chaque caractère, mets à jour sa position dans le dictionnaire. Les nouvelles positions remplacent les anciennes.

```python:ex-bm-table

def derniere_occurrence(motif):
    """Renvoie le dictionnaire des derniers indices des caractères."""
    dernier = {}
    # Parcours les indices du motif et complète le dictionnaire.
    
    return dernier

print(derniere_occurrence("ABRA"))
```

```python-test:ex-bm-table
assert derniere_occurrence("ABRA") == {"A": 3, "B": 1, "R": 2}, "Conserve la dernière occurrence de A."
assert derniere_occurrence("BANANE") == {"B": 0, "A": 3, "N": 4, "E": 5}, "Attention aux lettres répétées."
assert derniere_occurrence("AAAA") == {"A": 3}, "Le dernier indice de A est 3."
assert derniere_occurrence("") == {}, "Le motif vide produit un dictionnaire vide."
assert derniere_occurrence("XYZ") == {"X": 0, "Y": 1, "Z": 2}, "Vérifie les indices."
print("✅ Prétraitement correct !")
```

:::collapsible 💡 Indice 1 — Parcourir les indices
Utilise `for i in range(len(motif)):`. Le caractère à l'indice `i` s'écrit `motif[i]`.
:::

:::collapsible 🔍 Indice 2 — Mettre à jour le dictionnaire
À chaque tour, écris `dernier[motif[i]] = i`. Si la lettre a déjà été rencontrée, son ancienne position est remplacée.
:::

## 5. Utiliser la table pour décaler le motif

Le **mauvais caractère** est la lettre du texte rencontrée au premier désaccord. Garde le texte fixe et fais glisser le motif vers la droite.

### Si la lettre est présente

On cherche `ABRA` dans `ZZABRA`. Compare d’abord la dernière lettre du motif avec la lettre juste au-dessus.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Texte | Z | Z | A | **B** | R | A |
| Premier essai | A | **B** | R | A | | |
| Essai suivant | | | A | **B** | R | A |

En colonne 3, le `A` du motif rencontre le `B` du texte. Pour aligner les deux `B`, celui du motif doit passer de la colonne 1 à la colonne 3. **De 1 à 3, il avance de `3 - 1 = 2` cases.** Un seul pas placerait le `R` sous le `B` : on peut donc écarter ce départ.

### Si la lettre est absente

Reprends `ABRA` dans `ZZZZZZZZABRA`. Au premier essai, le motif rencontre le `Z` de la colonne 3. Tant qu’il couvre ce `Z`, il ne peut pas correspondre. On reprend donc juste après, en colonne 4.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | Z | Z | Z | Z | Z | Z | Z | Z | A | B | R | A |
| Départ 0 | A | B | R | A |  |  |  |  |  |  |  |  |
| Départ 4 |  |  |  |  | A | B | R | A |  |  |  |  |
| Départ 8 |  |  |  |  |  |  |  |  | A | B | R | A |

Pourquoi utiliser **`-1`** pour une lettre absente ? Imagine une case juste avant l’indice 0 du motif. Aligner cette case imaginaire sur le `Z` place le début du motif juste après lui. Le même calcul donne alors `3 - (-1) = 4`.

Le saut dépend de **l’endroit du désaccord**. Avec `ABRA` sous `AXRABRA`, les lettres `A` et `R` correspondent à droite avant que `B` rencontre `X` à l’indice 1. Deux cases suffisent pour dépasser ce `X` : `1 - (-1) = 2`. Avancer systématiquement de quatre ferait manquer l’occurrence qui commence à l’indice 3.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | A | X | R | A | B | R | A |
| Départ 0 | A | B | R | A |  |  |  |
| Après le saut de 2 |  |  | A | B | R | A |  |
| Occurrence |  |  |  | A | B | R | A |

:::reminder Du dessin au calcul
Appelons `j` l’indice du désaccord dans le motif et `position` le dernier indice du mauvais caractère dans le motif. On avance de **`max(1, j - position)`** cases. Si la dernière occurrence est à droite de `j`, la différence est négative. Le minimum d’une case permet alors d’essayer le départ suivant.
:::

### ✍️ Question 4 — Calculer les décalages

Pour le motif `"ABRA"`, complète le tableau suivant. La table des dernières occurrences est `{"A": 3, "B": 1, "R": 2}`.

| Indice du désaccord `j` | Caractère du texte `c` | Dernière occurrence de `c` | Décalage |
|:---:|:---:|:---:|:---:|
| `3` | `Z` | ? | ? |
| `3` | `B` | ? | ? |
| `1` | `X` | ? | ? |
| `2` | `A` | ? | ? |

```reponse:bm-q-decalages
Complète les quatre lignes et explique pourquoi le dernier décalage vaut au moins 1.
```

:::collapsible 💡 Indice
Si un caractère n'existe pas dans le motif, sa dernière occurrence vaut `-1`. Puis calcule `max(1, j - position)`.
:::

### Vérifie que tu sais passer du décalage au prochain départ

Dans `ZZZZABRA`, suppose que tu examines le départ `2` avec le motif `ABRA`. Observe l’alignement ci-dessous. Sous quelle colonne du texte se trouve la dernière lettre du motif ? Quelle lettre du texte y lis-tu ? Utilise la table pour calculer **de combien** avancer, puis indique **à quel indice** reprendre.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | Z | Z | Z | Z | A | B | R | A |
| Départ 2 |  |  | A | B | R | A |  |  |

```reponse:bm-q-prochain-depart
Colonne dans le texte, lettre lue, indice dans la table, décalage et prochain départ…
```

:::collapsible Vérifier mon raisonnement
Le désaccord est en colonne `2 + 3 = 5`, sous le `B` du texte. La table donne `1` pour `B`. On avance de `3 - 1 = 2` cases : le prochain départ est `2 + 2 = 4`.

| Colonne | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Texte | Z | Z | Z | Z | A | B | R | A |
| Départ 2 |  |  | A | B | R | A |  |  |
| Départ 4 |  |  |  |  | A | B | R | A |
:::

Tu peux maintenant coder ces deux étapes : repérer le désaccord, puis calculer le déplacement.

### 🧪 Exercice 2 — Comparer depuis la droite

Écris la fonction `premier_desaccord(texte, motif, debut)`.

Elle compare le motif avec la partie du texte qui commence à l'indice `debut`, :b[en partant de la droite] :
- elle renvoie :b[l'indice `j` dans le motif] du premier caractère différent rencontré ;
- elle renvoie `-1` si :b[tous les caractères correspondent].

On suppose que le motif tient entièrement dans le texte à partir de `debut`.

```python:ex-bm-desaccord
def premier_desaccord(texte, motif, debut):
    """Compare de droite à gauche ; renvoie l'indice du désaccord ou -1."""
    j = len(motif) - 1
    # Tant que j >= 0 et que les caractères sont égaux,
    # passe au caractère situé à gauche.
    
    return j

print(premier_desaccord("ZZABRA", "ABRA", 0))  # 3
print(premier_desaccord("ZZABRA", "ABRA", 2))  # -1
```

```python-test:ex-bm-desaccord
assert premier_desaccord("ZZABRA", "ABRA", 0) == 3, "Le désaccord est à l'indice 3 du motif."
assert premier_desaccord("ZZABRA", "ABRA", 2) == -1, "Le motif correspond complètement."
assert premier_desaccord("AXRA", "ABRA", 0) == 1, "Commence par comparer depuis la droite."
assert premier_desaccord("ABRX", "ABRA", 0) == 3, "Le dernier caractère ne correspond pas."
assert premier_desaccord("ABRA", "ABRA", 0) == -1, "Tout correspond."
print("✅ Comparaison de droite à gauche correcte !")
```

:::collapsible 💡 Indice 1 — Conditions de la boucle
Une boucle `while` peut continuer tant que `j >= 0` et que `motif[j] == texte[debut + j]`.
:::

:::collapsible 🔍 Indice 2 — Se déplacer vers la gauche
Pour examiner le caractère précédent du motif, exécute `j -= 1`. Lorsque tous les caractères correspondent, `j` devient `-1`.
:::

### 🧪 Exercice 3 — Calculer un décalage

Écris la fonction `decalage_mauvais_caractere(j, c, dernier)` qui renvoie le nombre de positions à décaler après une différence.

`dernier` est le dictionnaire des dernières occurrences déjà calculé.

:::info 🐍 Rappel sur les dictionnaires
`dernier.get(c, -1)` renvoie la valeur associée à `c` si la clé existe, et `-1` sinon. Par exemple, pour `{"A": 3, "B": 1, "R": 2}` : `dernier.get("B", -1)` vaut `1`, tandis que `dernier.get("Z", -1)` vaut `-1`.
:::

```python:ex-bm-decalage
def decalage_mauvais_caractere(j, c, dernier):
    """Renvoie le décalage proposé par la règle du mauvais caractère."""
    # Retrouve le dernier indice de c (ou -1).
    # Puis applique la règle avec max(1, ...).
    pass

positions = {"A": 3, "B": 1, "R": 2}
print(decalage_mauvais_caractere(3, "Z", positions))  # 4
print(decalage_mauvais_caractere(3, "B", positions))  # 2
```

```python-test:ex-bm-decalage
p = {"A": 3, "B": 1, "R": 2}
assert decalage_mauvais_caractere(3, "Z", p) == 4, "Un Z absent permet un décalage de 4."
assert decalage_mauvais_caractere(3, "B", p) == 2, "Le B est à l'indice 1."
assert decalage_mauvais_caractere(1, "X", p) == 2, "Le X est absent."
assert decalage_mauvais_caractere(2, "A", p) == 1, "Le décalage minimal est 1."
assert decalage_mauvais_caractere(3, "R", p) == 1, "Le R est à l'indice 2."
print("✅ Décalages corrects !")
```

:::collapsible 💡 Indice 1 — Chercher la position
Stocke `dernier.get(c, -1)` dans une variable appelée `position`.
:::

:::collapsible 🔍 Indice 2 — La formule
La fonction peut renvoyer `max(1, j - position)`.
:::

## 6. Réunir les étapes : rechercher le motif

Construis la table une seule fois. À chaque départ, `premier_desaccord` donne l’indice `j`. Si `j == -1`, tout le motif correspond : renvoie `debut`. Sinon, lis `c = texte[debut + j]` et ajoute à `debut` le décalage calculé. Arrête-toi dès que le motif dépasse la fin du texte.

### 🧪 Exercice 4 — Programmer la recherche simplifiée de Boyer-Moore

Complète les :b[quatre éléments manquants] dans la fonction suivante. Les trois fonctions des exercices précédents sont fournies ci-dessous pour que cet exercice puisse être testé :b[indépendamment des autres cellules].

```python:ex-bm-recherche
# Les fonctions auxiliaires sont déjà écrites pour cet exercice.
def derniere_occurrence(motif):
    dernier = {}
    for i in range(len(motif)):
        dernier[motif[i]] = i
    return dernier


def premier_desaccord(texte, motif, debut):
    j = len(motif) - 1
    while j >= 0 and texte[debut + j] == motif[j]:
        j -= 1
    return j


def decalage_mauvais_caractere(j, c, dernier):
    position = dernier.get(c, -1)
    return max(1, j - position)


def recherche_bm(texte, motif):
    """Renvoie la première occurrence, ou -1.

    Version simplifiée de Boyer-Moore : règle du mauvais caractère.
    """
    if motif == "":
        return 0

    dernier = derniere_occurrence(motif)
    debut = 0

    while debut <= len(texte) - len(motif):
        j = premier_desaccord(texte, motif, debut)

        if j == -1:
            return None  # À remplacer par le bon indice.

        # Retrouve le caractère du texte qui ne correspond pas.
        # caractere = ...

        # Calcule le décalage à partir du mauvais caractère.
        # decalage = ...

        debut += 1  # À remplacer par un décalage adapté.

    return -1

print(recherche_bm("ZZZZZZZZABRA", "ABRA"))  # Résultat attendu : 8
```

```python-test:ex-bm-recherche
assert recherche_bm("ZZZZZZZZABRA", "ABRA") == 8, "Le motif apparaît à l'indice 8."
assert recherche_bm("ZZABRA", "ABRA") == 2, "Le motif apparaît à l'indice 2."
assert recherche_bm("ABRACADABRA", "ABRA") == 0, "Une occurrence peut commencer à l'indice 0."
assert recherche_bm("BANANES", "ANA") == 1, "Trouve la première occurrence, même en cas de répétitions."
assert recherche_bm("AXRAABRA", "ABRA") == 4, "Les comparaisons peuvent échouer avant le premier caractère."
assert recherche_bm("ALGORITHME", "PY") == -1, "Le motif est absent."
assert recherche_bm("SALUT", "SALUT") == 0, "Le texte peut être égal au motif."
assert recherche_bm("AB", "ABRA") == -1, "Un motif plus long que le texte est absent."
assert recherche_bm("ABC", "") == 0, "Convention : le motif vide est à l'indice 0."
assert recherche_bm("", "") == 0, "Deux chaînes vides."
assert recherche_bm("", "A") == -1, "Aucun caractère à examiner."
assert recherche_bm("CAFE café", "café") == 5, "Les accents et la casse sont pris en compte."
print("✅ Recherche textuelle correcte !")
```

:::collapsible 💡 Indice 1 — Identifier le mauvais caractère
Si le désaccord est à l'indice `j` du motif, le caractère correspondant dans le texte est `texte[debut + j]`.
:::

:::collapsible 🔍 Indice 2 — Compléter la fonction
- En cas de correspondance complète, renvoie `debut`.
- Stocke `texte[debut + j]` dans `caractere`.
- Calcule `decalage_mauvais_caractere(j, caractere, dernier)`.
- Ajoute le décalage à `debut`.
:::

### ✍️ Question 5 — À quoi a servi le prétraitement ?

Pourquoi construire la table avant la première comparaison ? Explique comment elle servirait si tu cherchais le même motif dans un autre texte.

```reponse:bm-q-interet
Écris ta réponse ici…
```

:::collapsible 💡 Indice
Pense à une application qui recherche le :b[même mot] dans un grand nombre de textes. Le motif ne change pas : sa table des dernières occurrences non plus.
:::

## 7. Bilan

| Recherche naïve | Boyer-Moore (version étudiée) |
|---|---|
| Compare le motif depuis la :b[gauche]. | Compare le motif depuis la :b[droite]. |
| Après un échec, avance d':b[une position]. | Après un échec, peut avancer de :b[plusieurs positions]. |
| Ne prépare pas de table. | :b[Prétraite le motif] avec un dictionnaire. |
