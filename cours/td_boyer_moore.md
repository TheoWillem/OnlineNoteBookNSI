<div class="lesson-hero">
  <span class="eyebrow">TERMINALE NSI · ALGORITHMIQUE</span>
  <h1>🔎 TD — Recherche textuelle : Boyer-Moore</h1>
  <p>Comment retrouver un motif dans un texte sans vérifier chaque position une par une ? Découvrir les décalages de Boyer-Moore, comprendre l'intérêt du prétraitement et programmer une recherche guidée en Python.</p>
</div>

:::info Attendus du Bulletin officiel — Terminale NSI
Étudier la recherche d’un motif avec Boyer-Moore et expliquer l’intérêt de préparer le motif avant la recherche. L’étude du coût ne peut pas être exigée. [Programme de Terminale NSI, rubrique Algorithmique](https://cache.media.education.gouv.fr/file/SPE8_MENJ_25_7_2019/93/3/spe247_annexe_1158933.pdf)
:::

:::note 🎯 Objectifs
À la fin de ce TD, je sais :
- définir un :b[texte], un :b[motif] et une :b[occurrence] ;
- programmer la :b[recherche naïve] d'un motif ;
- comparer des caractères :b[de droite à gauche] ;
- construire une :b[table des dernières occurrences] à partir du motif ;
- utiliser cette table pour :b[décaler le motif] après une différence ;
- repérer un préfixe du motif qui permet de réutiliser une partie du suffixe déjà reconnu ;
- programmer une recherche textuelle inspirée de :b[Boyer-Moore] avec la règle du mauvais caractère.
:::

:::reminder 📌 Ce qui est attendu
L'objectif est de :s[comprendre le fonctionnement des décalages et l'intérêt du prétraitement du motif]. Nous n'étudierons pas la complexité mathématique de l'algorithme.

Nous utilisons une :b[version simplifiée de Boyer-Moore], fondée uniquement sur la :b[règle du mauvais caractère]. L'algorithme complet utilise aussi une autre règle, dite :b[du bon suffixe], que nous explorerons à la main après la programmation.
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

Pour ce TD, une fonction de recherche renverra :
- l'indice de la :b[première occurrence] si elle existe ;
- `-1` si le motif n'apparaît pas dans le texte.

:::info 💡 Une fonction Python existe déjà
`"BANANES".find("ANA")` renvoie `1` et `"BANANES".find("XYZ")` renvoie `-1`. Nous allons comprendre et programmer un algorithme de recherche plutôt que d'utiliser directement `find`.
:::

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
Les indices commencent à `0`. Pour `"INFORMATIQUE"`, le `M` de `"MAT"` se trouve à l'indice `5`.
:::

## 2. Une première méthode : la recherche naïve

Une première idée consiste à :b[placer le motif au début du texte], comparer ses caractères à ceux du texte, puis :b[avancer d'une position] si les caractères ne correspondent pas.

On répète jusqu'à trouver le motif ou atteindre la fin du texte.

Avant de coder, aligne `AAB` sous les trois premières lettres de `AAAB`. Les deux premières lettres correspondent. Où se produit le désaccord ? Avance le motif d'une case et recommence. À quel indice commence l'occurrence ?

:::reminder 🧠 Comment fonctionne cette méthode ?
- `debut` est l'indice auquel on :b[aligne le début du motif] dans le texte.
- `j` désigne le caractère du motif que l'on compare.
- On compare ici de :b[gauche à droite] : `j = 0`, puis `1`, puis `2`, etc.
- Après un échec, le motif repart :b[une position plus loin].
:::

### ✍️ Question 2 — Le problème de cette méthode

On cherche `"ABRA"` dans `"ZZZZZZZZABRA"`.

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

Dans ta fonction `recherche_naive`, chaque échec fait avancer `debut` d’une case. Reprenons la question 2 avec le même objectif : trouver la première occurrence. Peut-on parfois éliminer plusieurs départs d’un seul coup, en expliquant pourquoi chacun échouerait ? Boyer-Moore utilise deux idées :

1. :b[Comparer en commençant par la fin du motif] (de droite à gauche).
2. Après une différence, :b[décaler le motif de plusieurs positions lorsque c'est possible], au lieu d'avancer systématiquement d'une seule position.

Prenons le motif `"ABRA"`, de longueur `4`.

```text
Indices du motif : 0 1 2 3
Motif            : A B R A
                              ← on compare dans ce sens
```

On commence donc par `motif[3]`, puis on examine `motif[2]`, `motif[1]` et `motif[0]` tant que les caractères correspondent.

Mais :b[comment savoir de combien de positions décaler le motif après une différence ?] C'est le rôle du prétraitement.

## 4. Prétraiter le motif : mémoriser la dernière occurrence

:s[Le prétraitement consiste à analyser le motif avant de commencer la recherche.]

Pour chaque caractère du motif, on mémorise :b[le plus grand indice auquel il apparaît dans le motif]. On obtient un dictionnaire appelé ici :b[table des dernières occurrences].

Avec le motif `"ABRA"` :

| Indice | `0` | `1` | `2` | `3` |
|:---:|:---:|:---:|:---:|:---:|
| Caractère | `A` | `B` | `R` | `A` |

Le caractère `A` apparaît deux fois : aux indices `0` et `3`. On mémorise :b[`3`] parce qu'il s'agit de sa dernière occurrence.

| Caractère | `A` | `B` | `R` |
|:---:|:---:|:---:|:---:|
| Dernier indice | `3` | `1` | `2` |

Le dictionnaire correspondant est :

```python
{"A": 3, "B": 1, "R": 2}
```

Que doit contenir la table pour `Z` ? On a parcouru `ABRA` sans jamais lire de `Z`, donc on ne crée aucune entrée pour cette lettre. Plus tard, quand on interrogera le dictionnaire, on utilisera `dernier.get("Z", -1)`. La valeur `-1` signifie ici « aucun indice trouvé ». Les indices du motif commencent à `0`, donc aucune lettre ne peut avoir cette position dans notre table. On ne lit jamais `motif[-1]` pour traiter une absence : en Python, cette écriture lirait la dernière lettre.

La table décrit **où sont les lettres**. Pour savoir **de combien avancer**, il manque encore une information : à quel endroit la comparaison a-t-elle échoué ? Les deux situations suivantes vont montrer le lien.

### ✍️ Question 3 — Construire une table à la main

Construis la table des dernières occurrences du motif :b[`"BANANE"`]. Attention : certaines lettres apparaissent plusieurs fois.

| Caractère | `B` | `A` | `N` | `E` |
|:---:|:---:|:---:|:---:|:---:|
| Dernier indice | ? | ? | ? | ? |

```reponse:bm-q-table
Écris les quatre indices, puis le dictionnaire Python correspondant.
```

:::collapsible 💡 Indice
Écris d'abord les indices de chaque lettre : `B A N A N E` correspond aux indices `0 1 2 3 4 5`. Pour chaque lettre, conserve le plus grand indice.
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

Lorsqu'une comparaison échoue, on observe le :b[caractère du texte qui ne correspond pas]. On l'appelle le :b[mauvais caractère].

On cherche sa dernière occurrence dans le motif pour savoir de combien de positions le décaler vers la droite.

Pour lire les alignements, imagine le texte écrit sur une feuille et le motif sur une bande de papier que tu peux faire glisser. Les numéros des cases du **texte** restent sur la feuille. Les indices du **motif** voyagent avec la bande. Si la bande commence en colonne `debut`, sa lettre d’indice `j` se trouve sous la colonne `debut + j` du texte. C’est cette colonne que l’on observe quand deux lettres diffèrent.

### Situation A — Le caractère n'existe pas dans le motif

Cherchons `"ABRA"` dans `"ZZZZZZZZABRA"`.

```text
Indices : 012345678901
Texte   : ZZZZZZZZABRA
Motif   : ABRA
          ↑  ↑
             comparaison initiale à droite : A ≠ Z
```

Nous comparons d'abord le dernier `A` du motif (indice `3`) au `Z` du texte (indice `3`). Les caractères sont différents.

Or :b[`Z` est absent du motif]. Aucun alignement qui conserve ce `Z` dans l'espace couvert par les quatre lettres du motif ne pourra fonctionner.

Essaie mentalement les départs `1`, `2` et `3`. Dans les trois cas, une lettre de `ABRA` tombe encore sous le `Z` de la colonne `3`. Le premier départ qui laisse ce `Z` derrière le motif est `4`, la colonne juste après lui. Depuis le départ `0`, cela fait **4 cases** :

```text
Indices : 012345678901
Texte   : ZZZZZZZZABRA
Motif   :     ABRA
```

Un nouvel échec sur `Z` permet encore un décalage de `4` :

```text
Indices : 012345678901
Texte   : ZZZZZZZZABRA
Motif   :         ABRA
```

Cette fois, les quatre caractères correspondent, de :b[droite à gauche]. Le motif commence à l'indice :g[`8`].

:::reminder 🔎 Ce qui rend la méthode intéressante
La recherche naïve aurait essayé les positions de départ `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7` et `8`.

Ici, la version simplifiée de Boyer-Moore ne teste que les :g[positions `0`, `4` et `8`]. Le prétraitement permet d'éviter des alignements inutiles.
:::

**Est-ce toujours la longueur du motif ?** Essaie maintenant `ABRA` sur le texte `AXRABRA`. En comparant depuis la droite, le dernier `A` puis le `R` correspondent. C’est seulement à l’indice `j = 1` que le `B` rencontre `X`. Pour dépasser ce `X`, il suffit d’avancer le début de **2 cases**. La recherche reprend au départ `2` et doit encore vérifier les lettres. Un saut systématique de 4 passerait même au-delà de l’occurrence qui commence à l’indice `3` !

En général, le caractère absent est dans la colonne `debut + j` du texte. Le premier départ après lui est `debut + j + 1` : on a avancé de `j + 1` cases. On retrouve la longueur du motif seulement quand le désaccord porte sur sa dernière lettre.

### Situation B — Le caractère existe dans le motif

Cherchons maintenant `"ABRA"` dans `"ZZABRA"`.

```text
Indices : 012345
Texte   : ZZABRA
Motif   : ABRA
             ↑
             A ≠ B (indice 3 du motif)
```

Le mauvais caractère est :b[`B`]. Dans le motif `"ABRA"`, sa dernière occurrence est à l'indice :b[`1`].

Garde le doigt sur le `B` du **texte**, en colonne `3` : cette lettre reste fixe. Fais glisser le **motif** vers la droite. Voici ce qui passe sous ton doigt :

| Départ du motif | Lettre du motif sous le `B` du texte | Conclusion |
|---|---|---|
| `0` | `motif[3]`, soit `A` | Désaccord. |
| `1` | `motif[2]`, soit `R` | Ce départ échouerait aussi. |
| `2` | `motif[1]`, soit `B` | Les deux `B` sont alignés. Il reste à vérifier le reste du motif. |

**D’où vient `3 - 1 = 2` ?** Le `B` du motif était en colonne `1`. Il doit arriver en colonne `3`. De `1` à `2`, puis de `2` à `3`, il parcourt deux cases. Avec un départ quelconque, le même écart sépare les colonnes `debut + 1` et `debut + 3`. C’est pourquoi on peut soustraire directement les deux indices **dans le motif** : l’indice du désaccord moins l’indice du `B` à réaligner.

On peut retrouver le calcul avec une addition à trou : **colonne de départ du B + déplacement = colonne à atteindre**, donc `1 + ? = 3`. La soustraction répond à cette question. Les nombres `1`, `2`, `3` désignent trois colonnes, mais il n’y a que **deux passages** entre elles.

Pourquoi chercher la *dernière* occurrence de la lettre ? Imagine que le motif soit `BBRA`. Ses deux `B` se trouvent aux indices 0 et 1. Pour rejoindre un `B` du texte en colonne 3, celui d’indice 1 demande deux pas, celui d’indice 0 en demande trois. En avançant directement de trois pas, on sauterait l’alignement à deux pas avant même de l’avoir vérifié. Reprenons maintenant notre motif `ABRA` après son déplacement de deux cases.

```text
Indices : 012345
Texte   : ZZABRA
Motif   :   ABRA
```

Le motif est trouvé à l'indice :g[`2`].

### La règle du mauvais caractère

**Pourquoi représenter l’absence par `-1` ?** Sur ta bande de papier, imagine une case supplémentaire juste avant la première lettre. La première lettre porte le numéro `0` : la case imaginaire à sa gauche porte donc le numéro `-1`. Quand le caractère du texte est absent du motif, fais glisser cette case imaginaire sous lui. Où se trouve alors la première vraie lettre du motif ? **Juste après le caractère absent**, exactement là où l’on voulait reprendre. Cette case sert au raisonnement ; le programme ne crée aucune case supplémentaire.

| Où a-t-on rencontré la lettre absente ? | Déplacement de la case imaginaire | Saut obtenu |
|---|---|---|
| Face à l’indice `3` du motif | De `-1` à `3` : quatre pas | `4` |
| Face à l’indice `1` du même motif | De `-1` à `1` : deux pas | `2` |

Le motif a quatre lettres dans les deux lignes. Sa longueur reste donc la même, alors que le saut change. Si tu préfères raisonner sans case imaginaire, tu peux écrire deux branches : quand la lettre est absente, avance de `j + 1` ; quand elle est présente, consulte son indice. La convention `-1` permet de réunir ces deux calculs.

Les deux situations se rejoignent dans une seule soustraction. Pour une lettre présente à gauche du désaccord, `j - position` mesure la distance à parcourir. Pour une lettre absente, choisir `position = -1` donne exactement `j - (-1) = j + 1`, le saut justifié dans la situation A. Si on mettait la longueur `4` à la place, on obtiendrait par exemple `3 - 4 = -1` alors qu’on vient de justifier un saut de quatre cases.

Si la différence est détectée à l'indice `j` du motif et que le caractère du texte est `c`, on calcule :

```text
décalage = max(1, j - dernière_occurrence_de_c)
```

- `j` : indice du caractère du motif qui ne correspond pas ;
- `dernière_occurrence_de_c` : dernier indice du caractère `c` dans le motif, ou `-1` s'il est absent ;
- `max(1, ...)` : garantit que l'on avance :b[au moins d'une position].

:::info 💡 Pourquoi `max(1, ...)` ?
Il arrive que le caractère du texte soit présent dans le motif, mais à un indice :b[plus à droite que la différence]. Par exemple, si `motif[2]` (la lettre `R`) rencontre un `A`, la table donne `3` pour `A`. Le calcul `2 - 3 = -1` ferait reculer le motif. Cet alignement a déjà échoué et la table ne justifie ici aucun saut de plusieurs cases. `max(1, -1)` donne `1` : on essaie le départ suivant, comme dans la méthode naïve.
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

Dans `ZZZZABRA`, suppose que tu examines le départ `2` avec le motif `ABRA`. Dessine les deux lignes sur ton brouillon. Sous quelle colonne du texte se trouve la dernière lettre du motif ? Quelle lettre du texte y lis-tu ? Utilise la table pour calculer **de combien** avancer, puis indique **à quel indice** reprendre.

```reponse:bm-q-prochain-depart
Colonne dans le texte, lettre lue, indice dans la table, décalage et prochain départ…
```

:::collapsible Vérifier mon raisonnement
La dernière lettre du motif a l’indice `3`. Comme le motif commence en colonne `2`, cette lettre arrive en colonne `2 + 3 = 5`, sous le `B` du texte. Le `B` du motif (indice `1`) est pour l’instant en colonne `2 + 1 = 3`. Pour le placer en colonne `5`, il faut avancer de `5 - 3 = 2` cases. La formule locale donne le même déplacement, `3 - 1 = 2`. Le nouveau départ vaut donc `2 + 2 = 4`. À cet indice, on peut lire `ABRA` en entier.
:::

Dans les deux exercices suivants, tu vas répartir ce raisonnement entre deux fonctions. La première repère **où la comparaison échoue dans le motif**. La seconde utilise cette information pour calculer **de combien avancer**. La recherche complète réunira ensuite les deux résultats.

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

Nous disposons maintenant de trois outils :

| Fonction | Rôle |
|---|---|
| `derniere_occurrence(motif)` | :b[Prépare] une table à partir du motif. |
| `premier_desaccord(texte, motif, debut)` | Compare :b[de droite à gauche] pour un alignement donné. |
| `decalage_mauvais_caractere(j, c, dernier)` | Détermine de combien de positions :b[avancer]. |

Reprends `ZZABRA` avec `debut = 0`. La comparaison renvoie `j = 3`. On lit alors le caractère du **texte** avec `texte[debut + j]`, soit `B`. La table donne `1` pour `B`, donc on avance de `2` et `debut` devient `2`. Au deuxième essai, la comparaison renvoie `-1` : toutes les lettres correspondent. La fonction de recherche peut alors renvoyer **`debut`, soit `2`**, l’indice demandé par l’énoncé.

Voici comment enchaîner ces opérations sur un texte quelconque :

1. Prétraiter le motif : mémoriser la dernière occurrence de chaque lettre.
2. Placer le motif au début du texte (`debut = 0`).
3. Comparer les caractères depuis la droite.
4. Si tous les caractères correspondent, renvoyer `debut`.
5. Sinon, déterminer le mauvais caractère, calculer le décalage et avancer.
6. Recommencer tant que le motif tient dans le texte. Si rien n'est trouvé, renvoyer `-1`.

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

Explique en quelques lignes :
1. pourquoi on construit le dictionnaire :b[avant] la recherche ;
2. pourquoi on n'a pas besoin de parcourir de nouveau le motif à chaque désaccord pour retrouver la dernière position d'une lettre ;
3. dans quel cas ce dictionnaire pourrait être réutilisé pour plusieurs recherches.

```reponse:bm-q-interet
Écris ta réponse ici…
```

:::collapsible 💡 Indice
Pense à une application qui recherche le :b[même mot] dans un grand nombre de textes. Le motif ne change pas : sa table des dernières occurrences non plus.
:::

## 7. Quand le début du motif aide à réutiliser sa fin

Jusqu’ici, après un désaccord, ton programme a utilisé une seule lettre du texte. Pourtant, en comparant depuis la droite, il a parfois déjà reconnu plusieurs lettres avant d’échouer, comme `RA` dans `AXRABRA`. La règle du bon suffixe exploite aussi ces lettres. Pour comprendre laquelle de leurs parties pourra rester alignée, observons les deux extrémités du motif.

Un :b[préfixe] est un début du motif. Un :b[suffixe] en est une fin. Par exemple, `ABCAB` commence et finit par `AB`. On appelle :b[bord] un mot qui est à la fois préfixe et suffixe et qui est plus court que le motif entier.

### Observer un décalage

On cherche `ABCAB` dans `AXCABCAB`. Lis le premier alignement de droite à gauche. Un tiret indique une case hors du motif.

| Indice du texte | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Texte | A | X | C | A | B | C | A | B |
| Premier essai | A | B | C | A | B | – | – | – |
| Essai suivant | – | – | – | A | B | C | A | B |

1. On reconnaît successivement `B`, `A` et `C`. Le suffixe déjà reconnu, lu dans le sens habituel, est donc `CAB`. À l'indice 1, le `B` du motif rencontre un `X`.
2. Le motif ne contient aucune autre occurrence de `CAB`. Peut-on en réutiliser la fin ? Ses deux dernières lettres, `AB`, forment aussi le préfixe de `ABCAB`.
3. Un départ en 1 échouerait dès l'indice 2 du texte (`C` au lieu de `B`). Un départ en 2 échouerait au même indice (`C` au lieu de `A`). Le premier départ compatible avec les lettres reconnues est donc 3. On conserve les deux lettres du chevauchement en décalant de `5 - 2 = 3`.

:::reminder Deux règles pour choisir le décalage
Après un désaccord, si un suffixe non vide a été reconnu, la règle du :b[bon suffixe] cherche d'abord à le réaligner avec son occurrence précédente la plus à droite dans le motif, précédée d'une lettre différente de celle du désaccord dans le motif (ou située au début du motif). À défaut, on garde la plus longue fin du suffixe reconnu qui soit un préfixe du motif. Si sa longueur est `k` et celle du motif `m`, on décale de `m - k`. Sans chevauchement, `k = 0`.

Ces décalages dépendent seulement du motif et de l'indice du désaccord. On peut donc les préparer avant de lire le texte. Boyer-Moore retient le plus grand des deux décalages permis. Ici, le mauvais caractère propose 2, le bon suffixe propose 3. Si aucune lettre n'a été reconnue, le bon suffixe permet simplement d'avancer d'une case.
:::

### ✍️ Question 6 — Choisir le prochain alignement

Sur papier, aligne `BANAB` sous les cinq premières lettres de `BXNABANAB`. Compare depuis la droite. Quel suffixe reconnais-tu avant le désaccord ? Parmi ses fins de longueurs 3, 2 et 1, laquelle peux-tu aligner avec le début du motif ? Calcule le décalage, puis vérifie ton nouvel alignement dans le texte.

```reponse:bm-q-prefixe
Indique le suffixe reconnu, le préfixe conservé, le décalage et l'indice de l'occurrence.
```

:::collapsible Indice 1
Note les lettres qui coïncident et relis-les de gauche à droite.
:::

:::collapsible Indice 2
Pour chaque longueur envisagée, compare les dernières lettres reconnues aux premières lettres du motif.
:::

:::collapsible Correction
On reconnaît `NAB`, puis le `A` rencontre `X`. Ni `NAB` ni `AB` ne commencent le motif. On peut garder le `B` final. Le décalage vaut `5 - 1 = 4`. À partir de l'indice 4 du texte, on lit bien `BANAB`.
:::

## 8. Bilan et ouverture

| Recherche naïve | Boyer-Moore (version étudiée) |
|---|---|
| Compare le motif depuis la :b[gauche]. | Compare le motif depuis la :b[droite]. |
| Après un échec, avance d':b[une position]. | Après un échec, peut avancer de :b[plusieurs positions]. |
| Ne prépare pas de table. | :b[Prétraite le motif] avec un dictionnaire. |

:::success ✅ À retenir
:s[L'idée principale de Boyer-Moore est d'utiliser les informations connues sur le motif pour éviter certains alignements inutiles.] Le prétraitement transforme le motif en informations directement utilisables pour choisir les décalages.

La version programmée utilise uniquement le :b[mauvais caractère] ; la version complète tient également compte du :b[bon suffixe]. Nous n'avons pas besoin de calculer le coût de ces algorithmes.
:::

### ⭐ Pour aller plus loin (facultatif)

Dans notre fonction `recherche_bm`, la table est reconstruite à chaque appel.

Une application doit chercher le même motif dans 500 documents différents. Comment pourrais-tu modifier le programme pour :b[construire cette table une seule fois], puis la réutiliser ?

```reponse:bm-q-aller-plus-loin
Propose ton idée (quelques lignes suffisent).
```

:::collapsible ✅ Piste de réponse
On pourrait calculer `dernier = derniere_occurrence(motif)` une seule fois, puis passer `dernier` en paramètre à une fonction de recherche pour chaque document. Le prétraitement serait donc réutilisé.
:::
