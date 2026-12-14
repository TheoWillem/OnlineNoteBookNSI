<div class="lesson-hero">
  <span class="eyebrow">TERMINALE NSI · SYSTÈMES D’EXPLOITATION</span>
  <h1>Observer un processus dans le terminal</h1>
  <p>Quand le terminal attend que tu écrives, son processus existe-t-il encore ?</p>
</div>

:::info Attendus du Bulletin officiel — Terminale NSI
Observer des processus actifs ou en attente avec les outils du système. Décrire leur création et leur ordonnancement, puis repérer un risque d’interblocage.
:::

<!-- choix-systeme -->

## 1. Repérer deux processus

<!-- windows -->
Ouvre deux fenêtres **Windows PowerShell**. Nomme-les **A** et **B**. Tu utiliseras A pour observer B.

1. Dans **A puis B**, tape `$PID`. Ce nombre identifie le processus PowerShell de chaque fenêtre.
2. Dans **A**, tape `Get-Process` pour lister les processus. Retrouve les deux numéros dans la colonne `Id` et lis leur nom dans `ProcessName`.
<!-- /windows -->

<!-- linux -->
Ouvre deux terminaux **A** et **B**. Tu utiliseras A pour observer B. Si tu utilises un autre interpréteur que Bash, tape `bash` dans chaque fenêtre avant de commencer.

1. Dans **A puis B**, tape `echo $$`. La variable `$$` contient le PID de Bash et `echo` l’affiche.
2. Dans **A**, tape `ps -e` pour lister tous les processus. Retrouve les deux numéros dans la colonne `PID` et lis leur nom dans `CMD`.
<!-- /linux -->

### Question 1 — Un programme, deux fenêtres

Relève les deux PID et les noms associés. Comme pour les deux parties de Black Jack du cours, comment sais-tu que tu as deux processus distincts ?

```reponse:proc-deux-fenetres
A : …   B : …   Mon explication : …
```

## 2. Créer un processus et observer son attente

<!-- windows -->
Dans **B**, tape `powershell -NoProfile` pour démarrer un autre PowerShell sans charger tes réglages personnels. Tape ensuite `$PID`.
<!-- /windows -->

<!-- linux -->
Dans **B**, tape `bash` pour démarrer un autre interpréteur Bash. Tape ensuite `echo $$`.
<!-- /linux -->

L’invite réapparaît dans la même fenêtre. Le système vient de créer un processus avec son propre PID. L’ancien interpréteur attend que le nouveau se termine.

**Note le nouveau PID et laisse B en attente.** Dans A, remplace `4820` par ce numéro dans les commandes de ton système.

<!-- windows -->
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
<!-- /windows -->

<!-- linux -->
### Linux — Bash

```bash
ps -p 4820 -o pid,stat,comm
```

`-p` sélectionne le PID. Avec `-o`, tu choisis les colonnes affichées. Voici un exemple de résultat.

| PID | STAT | COMMAND |
|---|---|---|
| 4820 | S+ | bash |

Lis la première lettre de `STAT`. `S` indique une attente, ici celle d’une saisie. `R` regroupe les états prêt et en exécution. Le signe `+` indique que le processus appartient au groupe au premier plan du terminal.
<!-- /linux -->

### Question 2 — Qui peut avancer ?

Relève ce que tu observes dans A. Dans B, tape `echo Bonjour` puis valide. L’interpréteur affiche le message et attend à nouveau. Comme pour `input()` en Python, quel événement lui a permis de reprendre ?

```reponse:proc-attente
Nouveau PID, état(s) observé(s) et événement qui permet la reprise…
```

:::collapsible Pourquoi est-ce que je vois encore une attente ?
La commande donne un instantané. Quand tu reviens dans A, B a souvent déjà fini d’afficher le message.
:::

## 3. Vérifier la fin du processus

<!-- windows -->
1. Dans **B**, tape `exit` **une seule fois**. Le nouvel interpréteur se termine.
2. Dans **B**, tape `$PID`. Compare le résultat au premier numéro relevé dans B.
3. Dans **A**, tape `Get-Process -Id 4820` avec le PID du processus terminé. PowerShell devrait signaler qu’il ne le trouve plus.
<!-- /windows -->

<!-- linux -->
1. Dans **B**, tape `exit` **une seule fois**. Le nouvel interpréteur se termine.
2. Dans **B**, tape `echo $$`. Compare le résultat au premier numéro relevé dans B.
3. Dans **A**, tape `ps -p 4820 -o pid,stat,comm` avec le PID du processus terminé. Seuls les en-têtes devraient apparaître.
<!-- /linux -->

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
