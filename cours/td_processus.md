<div class="lesson-hero">
  <span class="eyebrow">TERMINALE NSI · SYSTÈMES D’EXPLOITATION</span>
  <h1>Observer un processus dans le terminal</h1>
  <p>Quand le terminal attend que tu écrives, son processus existe-t-il encore ?</p>
</div>

:::info Attendus du Bulletin officiel — Terminale NSI
Observer des processus actifs ou en attente avec les outils du système. Décrire leur création et leur ordonnancement, puis repérer un risque d’interblocage.
:::

<!-- choix-systeme -->

<!-- windows -->
Ouvre deux fenêtres **Windows PowerShell** côte à côte. Celle de gauche sera **A**, celle de droite **B**. Ces lettres servent juste à te repérer.
<!-- /windows -->

<!-- linux -->
Ouvre deux terminaux côte à côte. Celui de gauche sera **A**, celui de droite **B**. Pour travailler avec Bash, tape `bash` puis **Entrée** dans chacun. Si seule une nouvelle ligne de commande apparaît, tu peux continuer.
<!-- /linux -->

:::note Comment suivre les manipulations
Tape les commandes dans le terminal indiqué et valide chacune avec **Entrée**. Les tableaux et les résultats affichés en exemple servent à comparer avec ton écran. Tes numéros seront différents. Seul le nombre `4820` dans les commandes des parties 2 et 3 sera à remplacer.
:::

## 1. Retrouver deux processus dans la liste

<!-- windows -->
**Dans A, puis dans B**, tape exactement `$PID`, signe `$` compris. PowerShell affiche son identifiant de processus, appelé **PID**.

| Fenêtre | Commande à taper | Exemple de résultat |
|---|---|---|
| A | `$PID` | `3140` |
| B | `$PID` | `4260` |

**Dans A**, tape `Get-Process`. Cette commande liste les processus. Voici un extrait avec seulement les deux colonnes à lire.

| Id | ProcessName |
|---|---|
| 3140 | powershell |
| 4260 | powershell |

Cherche **tes deux numéros** dans `Id`, puis lis le nom sur la même ligne dans `ProcessName`. Si la liste est longue, remonte avec la molette.
<!-- /windows -->

<!-- linux -->
**Dans A, puis dans B**, tape exactement `echo $$`, avec une espace et deux signes `$`. Bash remplace `$$` par son identifiant de processus, appelé **PID**. La commande `echo` l’affiche.

| Fenêtre | Commande à taper | Exemple de résultat |
|---|---|---|
| A | `echo $$` | `3140` |
| B | `echo $$` | `4260` |

**Dans A**, tape `ps -e`. La commande `ps` affiche un instantané des processus et `-e` les sélectionne tous. Voici un extrait possible.

```text
  PID TTY          TIME CMD
 3140 pts/0    00:00:00 bash
 4260 pts/1    00:00:00 bash
```

Cherche **tes deux numéros** dans `PID`, puis lis le nom à droite dans `CMD`. Tu peux remonter avec la molette. Plusieurs lignes peuvent porter le nom `bash`.
<!-- /linux -->

### Question 1 — Un programme, deux fenêtres

Note tes deux PID et les noms associés. Comme pour les deux parties de Black Jack du cours, qu’est-ce qui permet de distinguer les deux processus ?

```reponse:proc-deux-fenetres
A : PID et nom…   B : PID et nom…   Je les distingue grâce à…
```

## 2. Créer un processus et observer son attente

### Dans B — Lancer un deuxième interpréteur

<!-- windows -->
Tape `powershell -NoProfile`. Cette commande lance un autre PowerShell dans B, sans charger tes réglages personnels. Quand tu peux de nouveau écrire après `PS …>`, tape `$PID`.
<!-- /windows -->

<!-- linux -->
Tape `bash` une nouvelle fois. Dès que la ligne de commande réapparaît, tape `echo $$`.
<!-- /linux -->

**Compare le nombre affiché au premier PID de B.** Dans notre exemple, on passe de `4260` à `4820`. La fenêtre est la même, mais un nouvel interpréteur a pris la main. Le premier attend sa fin.

### Dans A — Observer le nouveau PID

Laisse B ouverte sans rien y taper. **Dans les commandes suivantes, remplace uniquement `4820` par le nouveau PID de B.** Par exemple, si B vient d’afficher `7352`, utilise `7352`.

<!-- windows -->
**1. Retrouve le processus** en tapant cette commande dans A.

```powershell
Get-Process -Id 4820
```

L’option `-Id` limite la liste à ce PID. Tu dois retrouver une seule ligne, avec par exemple `4820` dans `Id` et `powershell` dans `ProcessName`.

**2. Observe ses fils d’exécution** dans A. Recopie aussi les parenthèses et les points devant `Threads` et `ThreadState`.

```powershell
(Get-Process -Id 4820).Threads.ThreadState
```

`.Threads` récupère les fils du processus. `.ThreadState` donne leur état au moment de la commande. Voici un exemple de sortie.

```text
Wait
Wait
Wait
```

Chaque ligne correspond à un **fil** du même processus. Note les états affichés sur ton poste. Le nombre de lignes peut varier.

| État | Ce que fait le fil |
|---|---|
| `Wait` | Il attend un événement. |
| `Ready` | Il est prêt à utiliser le processeur. |
| `Running` | Il exécute des instructions. |

Dans B, PowerShell attend ta prochaine commande. La mention `Wait` seule ne précise pas ce qu’attend chaque fil.
<!-- /windows -->

<!-- linux -->
Tape cette commande dans A. Garde les virgules entre les noms de colonnes.

```bash
ps -p 4820 -o pid,stat,comm
```

`-p` sélectionne le PID et `-o` choisit les colonnes affichées. Voici un exemple de sortie.

```text
  PID STAT COMMAND
 4820 S+   bash
```

Vérifie le numéro sous `PID` et le nom `bash` sous `COMMAND`. Note ensuite **la première lettre de `STAT`**.

| Symbole | Interprétation |
|---|---|
| `S` | Le processus attend un événement, ici une saisie. |
| `R` | Il est prêt ou en cours d’exécution. |
| `+` | Il appartient au groupe au premier plan du terminal. |
<!-- /linux -->

:::collapsible Je ne retrouve pas le nouveau processus
Vérifie que tu as utilisé le dernier numéro affiché dans B. Si tu as laissé 4820, la commande peut afficher un autre programme ou ne trouver aucun processus. Relis le PID dans B et recommence dans A.
:::

### Question 2 — Qu’est-ce qui déclenche la reprise ?

**Dans B**, tape `echo Bonjour` puis valide. Tu dois lire `Bonjour` sur la ligne suivante. L’interpréteur a exécuté ta commande, puis attend la suivante.

Quel état as-tu relevé depuis A avant la saisie ? Comme pour `input()` en Python, quelle action a permis à B de poursuivre ?

```reponse:proc-attente
Nouveau PID de B, état(s) observé(s) et action qui permet la reprise…
```

:::collapsible Pourquoi est-ce que je vois encore une attente ?
La commande donne un instantané. Quand tu reviens dans A, B a souvent déjà fini d’afficher le message.
:::

## 3. Vérifier la fin du processus

**Dans B**, tape `exit` **une seule fois**. Garde la fenêtre ouverte. L’interpréteur que tu viens de créer se termine.

<!-- windows -->
1. **Dans B**, tape `$PID`. Dans notre exemple, le résultat est de nouveau `4260`. Compare ton résultat avec ta réponse à la question 1.
2. **Dans A**, retape `Get-Process -Id 4820` en utilisant le PID du processus terminé (celui de la question 2).

PowerShell affiche normalement un message d’erreur indiquant qu’il ne trouve aucun processus ayant cet identifiant. Même si le texte apparaît en rouge, c’est le résultat attendu. Vérifie le numéro cité dans le message.
<!-- /windows -->

<!-- linux -->
1. **Dans B**, tape `echo $$`. Dans notre exemple, le résultat est de nouveau `4260`. Compare ton résultat avec ta réponse à la question 1.
2. **Dans A**, retape `ps -p 4820 -o pid,stat,comm` en utilisant le PID du processus terminé (celui de la question 2).

Tu devrais obtenir uniquement les titres des colonnes.

```text
  PID STAT COMMAND
```

La ligne qui contenait le PID et `bash` a disparu. Le système ne trouve plus de processus avec ce numéro.
<!-- /linux -->

### Question 3 — Qui a repris la main ?

Quel PID retrouves-tu dans B ? Explique pourquoi tu peux encore saisir des commandes après avoir terminé un processus.

```reponse:proc-retour
Je retrouve le PID … parce que …
```

## 4. Faire le lien avec le cours

Sur un seul processeur logique, le fil qui attend une saisie dans B est bloqué. Pendant ce temps, l’ordonnanceur peut choisir un fil prêt, par exemple celui qui exécute ta commande dans A.

### Question 4 — Attente ou interblocage ?

Dans le jeu des feutres, chaque joueur garde un feutre et attend celui de l’autre. Pourquoi donner davantage de temps de calcul aux deux joueurs ne résoudrait-il rien ? Qu’est-ce qui permet au contraire de débloquer la saisie dans B ?

```reponse:proc-interblocage
Compare ce que chacun attend et qui peut le lui fournir.
```

:::collapsible Vérifier mon raisonnement
Dans B, tu peux fournir la saisie attendue. Avec les feutres, chaque joueur doit obtenir les deux feutres pour marquer, puis les rendre. Or chacun garde celui dont l’autre a besoin. Cette attente circulaire empêche les deux joueurs d’avancer, même si on leur redonne la main.
:::
