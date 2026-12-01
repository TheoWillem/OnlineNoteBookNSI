<div class="lesson-hero">
  <span class="eyebrow">TERMINALE NSI · CRYPTOGRAPHIE</span>
  <h1>🔐 Mini-TD — Découvrir RSA et générer ses clés</h1>
  <p>Comprendre les clés publiques et privées, générer une paire RSA et apprendre à identifier et vérifier ses clés sous Windows et Linux.</p>
  <div class="lesson-meta"><span>💻 Windows / Linux</span><span>🗝️ Manipulation en terminal</span></div>
</div>

:::info Attendus du Bulletin officiel — Terminale NSI
Expliquer comment les chiffrements symétrique et asymétrique contribuent à sécuriser les communications. La manipulation de clés RSA illustre le rôle de la clé publique et de la clé privée. [Programme de Terminale NSI](https://cache.media.education.gouv.fr/file/SPE8_MENJ_25_7_2019/93/3/spe247_annexe_1158933.pdf)
:::

:::note 🎯 Objectifs
À la fin de ce mini-TD, je sais :
- distinguer :b[clé publique] et :b[clé privée] ;
- expliquer très simplement l’idée mathématique derrière RSA ;
- générer une paire de clés RSA avec `ssh-keygen` ;
- reconnaître les fichiers produits et expliquer ce que l'on peut partager ;
- afficher une clé publique, la retrouver depuis la clé privée et comparer leurs empreintes ;
- identifier les nombres `n`, `e`, `d`, `p` et `q` dans une clé RSA.
:::

## 1. RSA, c'est quoi ?

RSA est un :b[algorithme de cryptographie asymétrique] : il repose sur **deux clés mathématiquement liées**, mais qui n'ont pas le même rôle.

- La :g[**clé publique**] peut être communiquée à tout le monde.
- La :r[**clé privée**] est normalement conservée par son propriétaire.

Pour **chiffrer un message à destination d'Alice**, Bob peut utiliser la clé publique d'Alice. Seule la clé privée correspondante permet alors de le déchiffrer, si le système est correctement utilisé.

:::reminder 🧠 À retenir
:s[Dans une utilisation réelle, on partage la clé publique et on garde la clé privée confidentielle.] RSA peut aussi être utilisé pour les **signatures numériques** : on signe avec la clé privée, et on vérifie avec la clé publique.
:::

:::info 🔎 RSA et SSH : une différence importante
Dans ce TD, nous utilisons `ssh-keygen` pour **générer et observer une paire RSA**. Avec SSH, ces clés servent principalement à :b[prouver son identité par signature], et non à chiffrer directement un fichier ou un message.
:::

### 🔍 Comment RSA fonctionne-t-il ? (version simplifiée)

1. L'ordinateur choisit :b[deux très grands nombres premiers], appelés `p` et `q`.
2. Il les multiplie : `n = p × q`. Ce grand nombre sert à construire la :g[clé publique].
3. À partir des nombres secrets `p` et `q`, il calcule aussi une :r[clé privée], qui permet de réaliser l'opération inverse.
4. Pour envoyer un message secret, on le :b[chiffre avec la clé publique du destinataire]. Celui-ci le :b[déchiffre avec sa clé privée].

:::info 💡 Pourquoi est-ce sécurisé ?
Multiplier deux grands nombres premiers est facile pour un ordinateur. En revanche, :s[retrouver ces deux nombres à partir de leur produit] est extrêmement difficile lorsqu'ils sont suffisamment grands. C'est sur cette difficulté mathématique que repose une grande partie de la sécurité de RSA.

*Il s'agit d'une explication de principe : les utilisations réelles de RSA ajoutent des protections cryptographiques spécifiques.*
:::

## 2. Préparer l'ordinateur

### Étape 1 — Ouvrir un terminal

- :b[**Sous Windows**] : appuie sur la touche Windows, recherche **PowerShell** et ouvre l'application. Tu peux également utiliser **Windows Terminal** avec PowerShell.
- :b[**Sous Linux**] : ouvre l'application **Terminal**.

Les commandes du TD seront à saisir **dans ce terminal**, et non dans un programme Python.

### Étape 2 — Vérifier la présence d'OpenSSH

Saisis cette commande puis appuie sur **Entrée** :

`ssh -V`

**Résultat attendu :** une ligne indiquant la version d'OpenSSH (par exemple `OpenSSH_9.x`). Le numéro exact peut être différent.

:::collapsible 💡 Si la commande n'existe pas

Il faut installer le :b[client OpenSSH] :

| Système | Comment faire ? |
|---|---|
| Windows 10 / 11 | Recherche **Fonctionnalités facultatives** dans les paramètres de Windows, puis installe **Client OpenSSH** si nécessaire. Rouvre PowerShell ensuite. |
| Ubuntu / Debian | Exécute `sudo apt update`, puis `sudo apt install openssh-client`. |
| Fedora | Exécute `sudo dnf install openssh-clients`. |
| Arch Linux / CachyOS | Exécute `sudo pacman -S openssh`. |

Demande de l'aide avant d'installer un logiciel sur un poste géré par ton établissement.

:::

:::info 🔎 Pourquoi utilisons-nous SSH ?
`ssh-keygen` est un outil fourni avec OpenSSH. Nous l'utilisons ici pour **générer et observer des clés RSA**. Dans SSH, ces clés RSA servent à **l'authentification par signature** ; les manipulations suivantes ne chiffrent pas directement de messages.
:::

## 3. Générer et examiner une paire de clés RSA

### 🧪 Manipulation 1 — Générer deux clés liées

**Objectif :** créer une paire de clés RSA dans un dossier de travail, sans modifier les autres fichiers de l'ordinateur.

**1.** Reviens dans ton dossier personnel :

`cd ~`

**2.** Crée un dossier réservé au TD :

`mkdir td-rsa`

**3.** Entre dans ce dossier :

`cd td-rsa`

**4.** Exécute la commande de génération suivante (**identique sur Windows et Linux**) :

`ssh-keygen -t rsa -b 3072 -f cle_rsa_td -C "TD-NSI"`

**5.** Le terminal affiche deux demandes successives de *passphrase* (phrase de passe). Pour cette **clé de démonstration uniquement**, qui ne servira à aucun compte réel, appuie sur **Entrée** à chaque fois pour laisser la phrase de passe vide.

**Résultat attendu :** des messages indiquent que les fichiers `cle_rsa_td` et `cle_rsa_td.pub` ont été enregistrés. Le terminal peut également afficher un dessin en caractères (*randomart*), qui représente une empreinte de la clé.

:::info 🔐 Clés de démonstration et clés réelles
Les clés `cle_rsa_td` et `cle_rsa_td.pub` sont créées **uniquement pour ce TD** : elles ne protègent aucun compte ni aucune donnée réelle. Tu peux donc **les afficher, les étudier et faire des captures d'écran** pour ton travail.

Dans la vie courante, une clé privée utilisée pour un véritable service doit rester confidentielle. **Ne réutilise pas la clé de ce TD pour un compte réel.**

Si `ssh-keygen` propose de remplacer une clé qui existe déjà, réponds **non** afin de conserver ton travail précédent.
:::

### Comprendre les options de `ssh-keygen`

| Élément | Ce qu'il signifie |
|---|---|
| `ssh-keygen` | Outil qui crée les clés. |
| `-t rsa` | Choisit l'algorithme RSA. |
| `-b 3072` | Choisit une taille de module RSA de **3 072 bits**. |
| `-f cle_rsa_td` | Donne le nom de base des fichiers créés. |
| `-C "TD-NSI"` | Ajoute un commentaire pour reconnaître notre clé. |

:::reminder 🧠 Pourquoi 3 072 bits ?
Une clé RSA repose sur de très grands nombres. Plus le module est grand, plus sa factorisation est difficile avec les méthodes classiques connues. :s[Les 3 072 bits décrivent la taille du module RSA, pas le nombre de caractères du fichier.]
:::

### 🧪 Manipulation 2 — Identifier les fichiers

**Objectif :** retrouver les deux fichiers et comprendre lesquels seraient publics ou privés dans une utilisation réelle.

**1.** Affiche le contenu du dossier courant :

- **Windows (PowerShell)** : `Get-ChildItem`
- **Linux** : `ls -l`

Tu peux aussi ouvrir le dossier `td-rsa` dans l'explorateur de fichiers ou le gestionnaire de fichiers.

**2.** Repère ces deux fichiers :

| Fichier | Nature | Peut-on le communiquer ? |
|---|---|:---:|
| `cle_rsa_td` | :r[**Clé privée**] | :r[Non] |
| `cle_rsa_td.pub` | :g[**Clé publique**] | :g[Oui] |

La présence de `.pub` (*public*) permet ici d'identifier le fichier de clé publique. :s[Les deux fichiers forment une paire : ils sont mathématiquement liés.]

**Question.** Si Alice veut que Bob lui envoie un message confidentiel en utilisant RSA, lequel de ces deux fichiers pourrait-elle lui transmettre ? Lequel doit-elle conserver ?

```reponse:rsa-q-fichiers
Écris ta réponse ici…
```

:::collapsible 💡 Indice
Bob doit pouvoir obtenir une information qui lui permet de chiffrer un message **sans avoir la possibilité de le déchiffrer à la place d'Alice**.
:::

### 🧪 Manipulation 3 — Lire la clé publique

**Objectif :** observer à quoi ressemble une clé publique lorsqu'elle est enregistrée dans un fichier.

**1.** Dans le terminal (toujours dans le dossier `td-rsa`), affiche le contenu de `cle_rsa_td.pub` :

- **Windows (PowerShell)** : `Get-Content cle_rsa_td.pub`
- **Linux** : `cat cle_rsa_td.pub`

**2.** Observe la ligne qui s'affiche. Elle ressemble à cet exemple **raccourci et non fonctionnel** :

`ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAAB... TD-NSI`

| Partie | Interprétation |
|---|---|
| `ssh-rsa` | Indique le type de clé. |
| Longue suite de caractères | Représentation encodée des données de la clé publique ; ce n'est pas un message chiffré. |
| `TD-NSI` | Commentaire permettant de reconnaître la clé. |

**3.** Vérifie que la ligne commence bien par `ssh-rsa` et, dans notre exemple, se termine par `TD-NSI`.

**Question.** Pourquoi le fait de connaître le contenu du fichier `.pub` ne permet-il pas normalement de retrouver la clé privée associée ?

```reponse:rsa-q1
Écris ta réponse ici…
```

:::collapsible 💡 Indice
Repense à la multiplication de deux très grands nombres premiers et à la difficulté de retrouver ces facteurs à partir de leur produit.
:::

### 🧪 Manipulation 4 — Retrouver la clé publique à partir de la clé privée

**Objectif :** vérifier qu'une clé privée RSA permet de retrouver la clé publique qui lui correspond, mais pas l'inverse.

**1.** Exécute la commande suivante (**Windows et Linux**) :

`ssh-keygen -y -f cle_rsa_td`

L'option `-y` demande à l'outil d'**afficher la clé publique déduite de la clé privée**. Elle ne révèle pas la clé privée elle-même.

**2.** Compare le résultat à celui de la manipulation 3 (`cle_rsa_td.pub`) :

- les deux lignes commencent par `ssh-rsa` ;
- la longue partie encodée doit être :g[identique] ;
- le commentaire `TD-NSI` peut être présent dans l'une des lignes et absent de l'autre. Ce n'est pas un problème.

**Question.** Que démontre cette expérience ? Pourquoi ne peut-on pas faire l'opération inverse à partir de la seule clé publique ?

```reponse:rsa-q2
Écris ta réponse ici…
```

:::collapsible 💡 Indice
Une clé privée contient suffisamment d'informations pour reconstruire la clé publique. Une clé publique est conçue pour être diffusée sans permettre, en pratique, de calculer la clé privée correspondante.
:::

### 🧪 Manipulation 5 — Lire l'empreinte d'une clé

**Objectif :** comprendre comment reconnaître une clé longue sans devoir comparer tous ses caractères.

**1.** Affiche l'empreinte de ta clé publique (**Windows et Linux**) :

`ssh-keygen -l -f cle_rsa_td.pub`

**2.** Observe le résultat. Il ressemble à ceci (**empreinte fictive**) :

`3072 SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx TD-NSI (RSA)`

| Élément | Signification |
|---|---|
| `3072` | Taille du module RSA en bits. |
| `SHA256:...` | :b[Empreinte numérique] permettant d'identifier cette clé. |
| `TD-NSI` | Commentaire associé à la clé. |
| `(RSA)` | Type de la clé. |

L'empreinte est :b[un résumé calculé à partir de la clé publique]. Elle est bien plus courte que la clé complète et sert à comparer des clés ; elle ne permet pas de reconstruire la clé privée.

**3.** Affiche maintenant l'empreinte en partant du fichier de clé privée :

`ssh-keygen -l -f cle_rsa_td`

**4.** Compare les parties `SHA256:...` obtenues aux étapes 1 et 3. :g[Elles doivent être identiques], car les deux fichiers correspondent à la même paire de clés.

**Question.** Quelle taille de clé est indiquée ? Pourquoi comparer deux empreintes est-il plus pratique que comparer deux clés publiques complètes ?

```reponse:rsa-q3
Écris ta réponse ici…
```

:::collapsible 💡 Indice
Imagine que tu veuilles vérifier qu'une clé affichée sur un ordinateur est bien la même que sur un autre. Quelle information serait la plus facile à comparer ?
:::


### 🧪 Manipulation 6 — Examiner les nombres contenus dans une clé RSA

**Objectif :** retrouver les nombres mathématiques qui composent une clé RSA : le :b[module `n`], l':g[exposant public `e`], l':r[exposant privé `d`] et les deux :b[nombres premiers `p` et `q`].

Cette manipulation utilise **OpenSSL**, un outil qui permet notamment d'afficher les composants d'une clé RSA. Les nombres seront très longs : :s[tu n'as pas besoin de les recopier].

:::info 🔎 Observer les paramètres de RSA
Les valeurs `d`, `p` et `q` sont **normalement privées**. Dans cette expérience, nous pouvons les afficher et les examiner librement puisque la clé n'est utilisée que pour le TD. Nous travaillerons sur une **copie** afin de garder le fichier d'origine intact.
:::

**1. Vérifie qu'OpenSSL est disponible.** Dans le même terminal (PowerShell sur Windows, terminal sur Linux), exécute :

`openssl version`

**Résultat attendu :** une ligne commençant par `OpenSSL`, suivie d'un numéro de version.

:::collapsible 💡 Si OpenSSL n'est pas installé

- **Windows 10/11 (PowerShell)** : si `winget` est disponible et que l'installation est autorisée, exécute `winget install --id ShiningLight.OpenSSL.Light --exact`. Une fois l'installation terminée, suis les étapes Windows ci-dessous pour vérifier le `PATH`.
- **Ubuntu / Debian** : `sudo apt update` puis `sudo apt install openssl`.
- **Fedora** : `sudo dnf install openssl`.
- **Arch Linux / CachyOS** : `sudo pacman -S openssl`.

Sur un poste du lycée, demande l'accord de l'enseignant avant toute installation.

:::

:::note 🪟 Sous Windows — Rendre la commande `openssl` accessible

Après l'installation, il arrive que PowerShell affiche : **« Le terme 'openssl' n'est pas reconnu »**. Cela signifie généralement que Windows ne connaît pas l'emplacement du programme. Il faut ajouter le dossier contenant `openssl.exe` à la variable d'environnement :b[`Path`].

**1. Retrouve le dossier d'OpenSSL.** Dans l'Explorateur de fichiers, cherche `openssl.exe`. Avec l'installation *Win64 OpenSSL Light*, il se trouve souvent ici :

`C:\Program Files\OpenSSL-Win64\bin\openssl.exe`

Si tu le trouves à cet emplacement, le :b[dossier à ajouter] est :

`C:\Program Files\OpenSSL-Win64\bin`

**2. Ajoute ce dossier au `Path`.**

- Ouvre le menu **Démarrer** et recherche **« Modifier les variables d'environnement pour votre compte »**.
- Dans **Variables utilisateur**, sélectionne **`Path`**, puis **Modifier**.
- Clique sur **Nouveau** et colle le chemin du dossier contenant `openssl.exe` (le dossier `bin`, :b[pas le fichier `.exe`]).
- Valide avec **OK** jusqu'à fermeture des fenêtres.

**3. Ferme PowerShell et ouvre-le à nouveau.** Puis vérifie :

`openssl version`

**Résultat attendu :** un numéro de version d'OpenSSL. Si la commande n'est toujours pas reconnue, vérifie que le chemin ajouté correspond bien au dossier où se trouve `openssl.exe`.

:::

**2. Crée une copie de la clé privée** dans le dossier `td-rsa`, sans toucher à la clé d'origine :

| Windows (PowerShell) | Linux |
|---|---|
| `Copy-Item cle_rsa_td cle_rsa_analyse.pem` | `cp cle_rsa_td cle_rsa_analyse.pem` |

:::info 🔍 Pourquoi créer une copie ?
Le fichier `cle_rsa_td` est enregistré par défaut dans le format privé **OpenSSH**. OpenSSL ne lit pas directement ce format avec `openssl pkey`. Nous allons convertir :b[uniquement la copie] en format **PEM compatible avec OpenSSL**.
:::

**3. Convertis la copie au format PEM** (commande identique sous Windows et Linux) :

`ssh-keygen -p -m PEM -f cle_rsa_analyse.pem`

- Si le programme demande l'**ancienne phrase de passe**, appuie sur **Entrée** : tu avais laissé celle de la clé de démonstration vide.
- Lorsqu'il demande la **nouvelle phrase de passe**, appuie encore sur **Entrée**, puis confirme avec **Entrée**.
- Le message final doit indiquer que la clé a été enregistrée avec la nouvelle phrase de passe.

**4. Affiche les composants de la clé** (même commande sous Windows et Linux) :

`openssl pkey -in cle_rsa_analyse.pem -text -noout`

**Résultat attendu :** OpenSSL affiche notamment les intitulés suivants. Les valeurs exactes sont différentes pour chaque élève.

| Ce que tu lis | Symbole | Rôle |
|---|:---:|---|
| `modulus` | `n` | Grand entier public construit par multiplication : `n = p × q`. |
| `publicExponent` | `e` | Exposant utilisé avec la clé publique ; très souvent `65537`. |
| `privateExponent` | `d` | Exposant secret permettant l'opération RSA inverse. |
| `prime1` | `p` | Premier nombre premier secret. |
| `prime2` | `q` | Second nombre premier secret. |
| `exponent1`, `exponent2`, `coefficient` | — | Valeurs supplémentaires qui accélèrent les calculs avec la clé privée. |

Les longues suites telles que `a4:2f:...` représentent des nombres écrits en :b[**hexadécimal** (base 16)], octet par octet ; ce ne sont pas des nombres décimaux séparés. L'intitulé `publicExponent: 65537 (0x10001)` présente, par exemple, le même entier en décimal puis en hexadécimal.

:::reminder 🧠 Quel rapport avec « modulo » ?
Dans une version très simplifiée de RSA, un message est représenté par un nombre `m`. Les calculs utilisent le **reste de la division par `n`** :

- **Chiffrer** avec la clé publique `(n, e)` : `c = m^e mod n`.
- **Déchiffrer** avec la clé privée `(n, d)` : `m = c^d mod n`.

Par exemple, `13 mod 5 = 3`, car la division de 13 par 5 laisse un reste de 3.

Ces formules illustrent le mécanisme mathématique de base ; un chiffrement RSA réel ajoute des protections, notamment un remplissage (*padding*) sécurisé.
:::

**5. Réponds aux questions d'observation :**

- Quelle valeur décimale est affichée après `publicExponent` ?
- Quelle relation mathématique existe entre `modulus`, `prime1` et `prime2` ?
- Pourquoi les valeurs `privateExponent`, `prime1` et `prime2` doivent-elles rester secrètes ?

```reponse:rsa-q4-composants
1. Exposant public e :
2. Relation entre n, p et q :
3. Pourquoi certaines valeurs sont secrètes :
```

:::collapsible 💡 Indice — Identifier ce qui est public

La clé publique contient principalement `(n, e)`. Le propriétaire conserve `d` et les informations secrètes permettant de le calculer, notamment `p` et `q`.

:::

**6. Supprime la copie temporaire** pour ranger le dossier après l'observation. La clé originale `cle_rsa_td` est conservée.

| Windows (PowerShell) | Linux |
|---|---|
| `Remove-Item cle_rsa_analyse.pem` | `rm cle_rsa_analyse.pem` |

:::reminder 🗂️ Nettoyer le dossier
Vérifie que tu supprimes bien `cle_rsa_analyse.pem` : la clé d'origine `cle_rsa_td` doit rester dans le dossier pour le reste du TD.
:::

:::reminder 🧠 À retenir
- :g[La clé publique peut être partagée], mais la clé privée doit rester secrète.
- On peut :b[retrouver la clé publique à partir de la clé privée].
- Une :b[empreinte] permet de comparer plus facilement des clés ; elle ne remplace pas la clé elle-même.
- Une clé RSA contient notamment le :b[module `n`], les exposants `e` et `d`, et les facteurs secrets `p` et `q`.
:::

:::collapsible ✅ Correction des questions de manipulation
- **Manipulation 2** : Alice communique sa :g[clé publique] (`cle_rsa_td.pub`) et conserve sa :r[clé privée] (`cle_rsa_td`).
- **Manipulation 3** : les informations publiques ne suffisent pas à reconstruire la clé privée RSA en pratique avec des clés correctement générées ; cela nécessiterait notamment de résoudre un problème mathématique extrêmement difficile.
- **Manipulation 4** : la clé publique peut être déduite de la clé privée, puisque celle-ci contient les informations nécessaires. La clé publique seule ne permet pas de faire l'inverse en pratique.
- **Manipulation 5** : la taille annoncée est **3 072 bits** ; l'empreinte permet de comparer plus facilement deux clés, à condition de vérifier la valeur complète de l'empreinte.
- **Manipulation 6** : `publicExponent` vaut généralement **65537** ; le module vérifie `n = p × q`. Les valeurs `d`, `p` et `q` sont privées parce qu'elles permettraient de déchiffrer ou de reconstruire la clé privée.
:::

## 4. Faire le bilan

Pour chaque situation, indique **clé publique** ou **clé privée** :

| Situation | Quelle clé ? |
|---|---|
| Bob veut chiffrer un message pour qu'Alice puisse le lire. | … |
| Alice veut déchiffrer le message reçu. | … |
| Alice souhaite signer un document. | … |
| Bob souhaite vérifier la signature d'Alice. | … |

```reponse:rsa-bilan
1. Chiffrement pour Alice :
2. Déchiffrement par Alice :
3. Signature par Alice :
4. Vérification par Bob :
```

:::collapsible ✅ Correction du bilan
1. **Clé publique d'Alice** pour chiffrer à son intention.
2. **Clé privée d'Alice** pour déchiffrer.
3. **Clé privée d'Alice** pour signer.
4. **Clé publique d'Alice** pour vérifier la signature.

Ces rôles décrivent les usages de RSA avec des mécanismes de chiffrement et de signature adaptés ; la commande `ssh-keygen` ne réalise pas elle-même le chiffrement d'un message.
:::

:::success ✅ Ce qu'il faut retenir
- RSA est un :b[algorithme asymétrique] fondé sur une paire de clés.
- La :g[clé publique se partage] ; la :r[clé privée se protège].
- `ssh-keygen` permet de générer une paire RSA sur **Windows et Linux**.
- Une clé publique peut être retrouvée à partir de la clé privée, :b[mais l'inverse ne doit pas être réalisable en pratique] avec une clé correctement générée.
- RSA utilise notamment le module `n = p × q` et des calculs :b[modulo `n`].
:::

---

## 5. Ouverture — Il existe aussi AES !

Dans de nombreuses communications sécurisées, on utilise d’abord des :b[**mécanismes asymétriques**] pour authentifier les interlocuteurs et établir un secret commun. Les deux appareils peuvent ensuite utiliser une :g[**clé symétrique partagée**] pour chiffrer leurs échanges, car le chiffrement symétrique est :s[beaucoup plus rapide pour transmettre de grandes quantités de données].

Cette clé n’est pas nécessairement envoyée directement : elle peut être :b[calculée par les deux appareils à partir du secret établi]. Découvrons un algorithme très utilisé pour cette seconde étape : **AES**.

RSA n'est pas le seul algorithme de chiffrement. :b[**AES**] (*Advanced Encryption Standard*) est un algorithme de :g[**chiffrement symétrique**] : :s[la même clé secrète sert à chiffrer et à déchiffrer].

| RSA | AES |
|---|---|
| :b[Asymétrique] : clé publique et clé privée. | :b[Symétrique] : une clé secrète partagée. |
| Utile notamment pour les signatures et certains mécanismes cryptographiques asymétriques. | Très rapide pour chiffrer de grandes quantités de données. |
| Exemple étudié : module de **3 072 bits**. | Une clé peut mesurer **128, 192 ou 256 bits**. |

:::info 💡 Une clé plus courte signifie-t-elle moins de sécurité ?
Non ! La longueur d'une clé ne se compare pas directement entre deux algorithmes différents. Face aux attaques classiques connues, :g[AES-128] et :b[RSA-3072] offrent un niveau de sécurité estimé comparable, d'environ **128 bits**.

:::

**Question d'ouverture :** si AES chiffre rapidement les messages, quelle difficulté apparaît lorsque deux personnes ne possèdent pas encore la même clé secrète ?

*Documentation : [OpenSSH pour Windows — Microsoft](https://learn.microsoft.com/fr-fr/windows-server/administration/openssh/openssh_keymanagement) · [Manuel officiel de `ssh-keygen`](https://man.openbsd.org/ssh-keygen.1) · [Manuel OpenSSL `pkey`](https://docs.openssl.org/3.6/man1/openssl-pkey/)*
