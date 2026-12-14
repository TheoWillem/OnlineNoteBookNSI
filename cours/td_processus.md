<div class="lesson-hero">
  <span class="eyebrow">TERMINALE NSI · SYSTÈMES D’EXPLOITATION</span>
  <h1>Observer un processus dans le terminal</h1>
  <p>Quand le terminal attend que tu écrives, son processus existe-t-il encore ?</p>
</div>

:::info Attendus du Bulletin officiel — Terminale NSI
Observer des processus actifs ou en attente avec les outils du système. Décrire leur création et leur ordonnancement, puis repérer un risque d’interblocage.
:::

## 1. Repérer deux processus

Ouvre **deux fenêtres** sur le même ordinateur. Appelle-les **A** et **B**. Tu utiliseras A pour observer ce qui se passe dans B. Suis uniquement les consignes de ton système et valide chaque commande avec **Entrée**.

| | Windows | Linux |
|---|---|---|
| À ouvrir deux fois | Windows PowerShell | Terminal |
| Afficher son PID | `$PID` | `echo $$` |
| Lister les processus | `Get-Process` | `ps -e` |

Dans **A puis B**, affiche le PID. Le nombre obtenu identifie l’interpréteur de commandes de la fenêtre. Sous Linux, utilise Bash pour ce TD. Si ton terminal utilise un autre interpréteur, lance `bash` dans chaque fenêtre avant de commencer. Dans Bash, `$$` contient le PID et `echo` l’affiche.

Dans **A**, liste les processus. Sous Linux, `-e` étend la liste à tous les processus. Repère tes deux numéros dans la colonne `Id` ou `PID`. Lis le nom du programme dans `ProcessName` ou `CMD`.

### Question 1 — Un programme, deux fenêtres

Relève les deux PID et les noms associés. Comme pour les deux parties de Black Jack du cours, comment sais-tu que tu as deux processus distincts ?

```reponse:proc-deux-fenetres
A : …   B : …   Mon explication : …
```

## 2. Créer un processus et observer son attente

Dans **B**, lance un nouvel interpréteur, puis affiche son PID.

| Action dans B | Windows | Linux |
|---|---|---|
| Lancer le programme | `powershell -NoProfile` | `bash` |
| Lire le nouveau PID | `$PID` | `echo $$` |

L’invite réapparaît dans la même fenêtre. Le système vient de créer un processus avec son propre PID. L’ancien interpréteur attend que le nouveau se termine. Sous Windows, `-NoProfile` évite de charger les réglages personnels.

**Note le nouveau PID et laisse B en attente.** Dans A, remplace `4820` par ce numéro dans les commandes de ton système.

### Windows — PowerShell

```powershell
Get-Process -Id 4820
```

Avec `-Id`, PowerShell affiche uniquement le processus demandé. Vérifie son nom et son numéro. Pour connaître l’état de ses fils d’exécution, tape ensuite cette commande dans A.

```powershell
(Get-Process -Id 4820).Threads.ThreadState
```

`.Threads` récupère les fils du processus et `.ThreadState` affiche leur état. Tu peux donc obtenir plusieurs lignes pour un seul PID.

| Valeur possible | Que fait le fil ? |
|---|---|
| `Wait` | Il attend un événement. |
| `Ready` | Il est prêt à utiliser le processeur. |
| `Running` | Il exécute des instructions. |

### Linux — Bash

```bash
ps -p 4820 -o pid,stat,comm
```

`-p` sélectionne le PID. Avec `-o`, tu choisis les colonnes affichées. Voici un exemple de résultat.

| PID | STAT | COMMAND |
|---|---|---|
| 4820 | S+ | bash |

Lis la première lettre de `STAT`. `S` indique une attente, ici celle d’une saisie. `R` regroupe les états prêt et en exécution. Le signe `+` indique que le processus appartient au groupe au premier plan du terminal.

### Question 2 — Qui peut avancer ?

Relève ce que tu observes dans A. Dans B, tape `echo Bonjour` puis valide. L’interpréteur affiche le message et attend à nouveau. Comme pour `input()` en Python, quel événement lui a permis de reprendre ?

```reponse:proc-attente
Nouveau PID, état(s) observé(s) et événement qui permet la reprise…
```

:::collapsible Pourquoi est-ce que je vois encore une attente ?
La commande donne un instantané. Quand tu reviens dans A, B a souvent déjà fini d’afficher le message. Sous Windows, plusieurs fils peuvent aussi attendre des événements différents.
:::

## 3. Vérifier la fin du processus

1. Dans **B**, tape `exit` **une seule fois**. Le nouvel interpréteur se termine.
2. Dans **B**, affiche à nouveau le PID avec `$PID` ou `echo $$`. Compare-le au premier numéro relevé dans B.
3. Dans **A**, recherche le PID du processus terminé avec `Get-Process -Id 4820` ou `ps -p 4820 -o pid,stat,comm`, en adaptant le numéro.

Sous Windows, PowerShell signale normalement qu’il ne trouve plus le processus. Sous Linux, il ne reste généralement que les en-têtes.

:::collapsible Le processus est déjà introuvable avant exit
Vérifie que tu as remplacé 4820 par le dernier PID lu dans B. Si tu as fermé B, reprends la manipulation avec une nouvelle fenêtre.
:::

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
