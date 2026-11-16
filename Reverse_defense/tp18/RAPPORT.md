# 🔒 TP18 — Travail individuel `tp18/tp/` : rapport

## 👀 Aperçu

![Contenu de tp18\ : les deux binaires à comparer, et le dossier tp\ à compléter](captures/apercu.png)

Vue d'ensemble du dossier `tp18\` : `vulnerable.exe` (fautif) et
`securise.exe` (corrigé, fourni pour vérifier le raisonnement) à comparer
avec la même charge, et `tp\securise.c` à compléter.

## 📋 Contexte

Correction à la source du programme vulnérable des jours précédents, par deux changements ciblés dans `tp/securise.c` : lecture bornée (`fgets` au lieu de `scanf("%s", ...)`) et effacement du secret en mémoire (`memset`) avant la fin de la fonction. Vérification en rejouant le ret2win contre `vulnerable.exe` (marche) et `securise.exe` (ne marche plus).

**Livrables** (consignes individuelles) :

- le fichier `tp/securise.c` corrigé (les deux TODO **et** le bonus, devenu obligatoire) ;
- le binaire compilé `tp/securise_test.exe` ;
- l'explication de l'exploitation de la version non corrigée et de la raison pour laquelle la version corrigée la bloque (section 2) ;
- un rappel d'ASLR, DEP et canaris de pile, avec leurs avantages/inconvénients face à une simple correction du code (section 4).

## 🧭 Méthode

1. Compléter `tp/securise.c` (fait, voir ci-dessous).
2. Mesurer le décalage avec `outils/motif.py` contre `vulnerable.exe` (différent du Jour 3 — ce programme a un champ `secret` en plus) :

   ```powershell
   python motif.py gen 200 > motif.bin
   type ..\outils\motif.bin | .\vulnerable.exe
   ```

   Crash observé **sous x32dbg** (débogage JIT, interception automatique
   de l'exception), `EIP = 41366441` :
   ![Crash intercepté par x32dbg, EIP = 41366441](captures/x32dbg-crash-eip.png)

   `motif.py find` sur cette valeur redonne le décalage :
   ![python motif.py find 0x41366441 → 108](captures/motif-find-108.png)
   → **108**, re-mesuré nous-mêmes (pas seulement recopié depuis
   `outils/README.md`, qui donnait la même valeur en exemple).
3. Fabriquer la charge (`outils/payload.py`, `OFFSET=108`, adresse de `win()`), l'envoyer aux deux binaires.

## 🛠️ 1. Corrections apportées

### 🚦 Point de départ réellement observé

Le fichier `tp/securise.c`, tel que trouvé avant toute modification,
avait en réalité le **TODO(1) déjà fait** (`fgets` déjà actif, aucune
ligne `scanf`) et **seul le TODO(2) restait à faire** (`memset`
commenté) :

```c
static void traiter(void)
{
    char secret[32];
    char buf[64];

    strcpy(secret, "cle-temporaire-en-clair");
    printf("Entrez le code d'acces : ");
    fflush(stdout);

    /* TODO(1) : remplacer la lecture non bornee par une lecture BORNEE.
       - Supprimez la ligne scanf ci-dessous.
       - Activez (decommentez) le fgets, qui ne lit jamais plus que la taille
         du tampon. */
    fgets(buf, sizeof(buf), stdin);
    buf[strcspn(buf, "\r\n")] = '\0';

    printf("Code recu : %s\n", buf);

    /* TODO(2) : effacer le secret de la memoire avant de quitter la fonction. */
    /* memset(secret, 0, sizeof(secret)); */     /* <<< A ACTIVER   */
    (void)secret;
}
```

Le commentaire du TODO(1) décrit un `scanf("%s", buf)` à supprimer, mais
cette ligne n'était déjà plus présente dans le fichier reçu — seule la
trace du commentaire en témoigne. Pour référence, ce `scanf` non borné
est bien celui de `vulnerable.c` (confirmé en Ghidra ci-dessous) :
identique, aucune limite de taille, c'est la faille exploitée en
TP14/TP15. `secret`, lui, n'était pas encore effacé : il restait lisible
en mémoire tant que le process tournait, c'est la faille exploitée en
TP11–TP13. Notre contribution réelle sur les deux TODO porte donc
seulement sur le TODO(2) ; le TODO(1) a été vérifié (correct, conforme à
l'énoncé) plutôt que refait.

### ✔️ Code complété (les deux TODO faits)

```c
static void traiter(void)
{
    char secret[32];
    char buf[64];

    strcpy(secret, "cle-temporaire-en-clair");
    printf("Entrez le code d'acces : ");
    fflush(stdout);

    fgets(buf, sizeof(buf), stdin);
    buf[strcspn(buf, "\r\n")] = '\0';

    printf("Code recu : %s\n", buf);

    memset(secret, 0, sizeof(secret));
}
```

- **TODO(1)** : `fgets(buf, sizeof(buf), stdin)` ne lit jamais plus que la
  taille de `buf` (64 octets), contrairement à `scanf("%s", buf)` qui
  l'ignore — neutralise le débordement de tampon.
- **TODO(2)** : `memset(secret, 0, sizeof(secret))` efface le secret de la
  mémoire avant que la fonction ne rende la main — neutralise sa lecture
  après coup.

*(Version finale retenue dans le fichier, avec durcissement supplémentaire : voir le Bonus plus bas.)*

### 🔍 Vérification Ghidra (décompilation des deux binaires fournis)

Pour confirmer que ces corrections sont bien celles réellement compilées
dans les binaires fournis par le prof — pas juste supposées depuis la
source :

![traiter() décompilée dans vulnerable.exe](captures/ghidra-vulnerable-traiter.png)

`vulnerable.exe` : `traiter()` décompilée confirme `scanf("%s", local_6c)`
non borné, `secret` (24 octets, `"cle-temporaire-en-clair"`) stocké juste
avant `buf` (64 octets) sur la pile, aucun canari. `win()` est à
`0x401648` — exactement l'adresse donnée en exemple dans
`outils/README.md`.

![traiter() décompilée dans securise.exe (début)](captures/ghidra-securise-traiter-1.png)
![traiter() décompilée dans securise.exe (suite)](captures/ghidra-securise-traiter-2.png)

`securise.exe` : `traiter()` décompilée confirme bien `fgets(buf, 0x40, stdin)`, `strcspn` pour couper `\r\n`, puis `memset(secret, 0, 0x20)` —
identique à `securise.c`. Canari de pile actif
(`___stack_chk_guard`/`___stack_chk_fail`), cohérent avec la compilation
"AVEC protections" mentionnée dans l'en-tête du fichier source.

**Point relevé en vérifiant l'assembleur (pas juste la source) :** dans le binaire compilé `securise.exe`, le `memset(secret, ...)` n'est exécuté que **si `fgets` a réussi** (`if (iVar2 != 0) { ...; memset(...); }`). Si `fgets` échoue (EOF, flux fermé), le secret n'est jamais effacé. Ce n'est pas un des deux TODO demandés par l'énoncé — `securise.exe` est fourni tel quel, pas recompilé par nous — mais c'est une limite réelle de cette correction, corrigée dans notre propre `tp/securise.c` (voir Bonus ci-dessous).

## ✅ 2. Exploiter la version non corrigée, et pourquoi la corrigée bloque

### 💣 Comment on exploite `vulnerable.exe` (ret2win)

`vulnerable.exe` lit l'entrée avec `scanf("%s", buf)` : **aucune borne de
taille**. Le tampon `buf` fait 64 octets, mais `scanf` écrit autant d'octets
que l'entrée en contient, débordant sur la pile. En écrivant assez loin, on
écrase l'**adresse de retour** de `traiter()`. L'exploitation, étape par
étape :

1. **Mesurer le décalage** jusqu'à l'adresse de retour : motif cyclique
   envoyé sous x32dbg, `EIP = 41366441`, puis `motif.py find` → **108
   octets** (voir Méthode).
2. **Fabriquer la charge** : 108 octets de remplissage, suivis de l'adresse
   de `win()` (`0x00401648`, lue en Ghidra) en petit-boutiste — c'est ce que
   produit `payload.py` (`OFFSET = 108`, `WIN_ADDR = 0x00401648`).
3. **Envoyer la charge** : à la fin de `traiter()`, l'instruction `ret`
   dépile l'adresse de retour corrompue et saute dans `win()`, une fonction
   que le programme n'appelle jamais normalement — elle affiche le drapeau.

```powershell
python payload.py > payload.bin
type ..\outils\payload.bin | .\vulnerable.exe
```

![vulnerable.exe : ret2win réussi](captures/vulnerable-ok.png)

`vulnerable.exe` : le flux saute bien vers `win()` — `">>> Execution detournee vers win()."` puis `">>> Drapeau : TP18{code_a_durcir}"`.

### 🛡️ Pourquoi la version corrigée bloque cette attaque

`securise.exe` lit avec `fgets(buf, sizeof(buf), stdin)` : la lecture est
**bornée** à 64 octets, `fgets` n'écrit jamais au-delà du tampon. Le
débordement n'a donc pas lieu, l'adresse de retour n'est jamais atteinte, et
la **même** charge est simplement tronquée — sans aucun détournement.

```powershell
type ..\outils\payload.bin | .\securise.exe
```

![securise.exe : ret2win bloqué](captures/securise-bloque.png)

`securise.exe` : la même charge est tronquée par `fgets`
(`"Code recu : AAAAAAAA..."`, coupée à la taille du tampon) et le
programme termine normalement (`"Fin normale du programme."`) — `win()`
n'est jamais atteint. (Le second défaut, le secret en clair, est traité par
le `memset` : il n'apparaît plus en mémoire après la fonction — cf. le
tableau ci-dessous.)

## 📊 3. Tableau correction → attaque neutralisée

| Correction                           | Attaque neutralisée                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------- |
| Lecture bornée (`fgets` + taille) | Débordement de tampon / ret2win (TP14, TP15)                                   |
| Effacement du secret (`memset`)    | Lecture du secret en RAM (TP11–TP13 : Cheat Engine, dump mémoire, débogueur) |

## 🛡️ 4. ASLR, DEP et canaris de pile — rappel et comparaison avec la correction du code

Les trois protections mémoire étudiées au TP15 ne corrigent **pas** le bug :
elles rendent son **exploitation** plus difficile. Rappel de chacune, puis
leurs avantages/inconvénients face à une simple correction du source.

### 🐤 Canari de pile (stack canary / stack protector)

Le compilateur insère une valeur sentinelle (le « canari ») entre les
variables locales et l'adresse de retour sauvegardée. Avant que la fonction
ne rende la main, il vérifie que cette valeur est intacte. Un débordement
qui veut écraser l'adresse de retour écrase forcément le canari d'abord : la
vérification échoue et le programme s'arrête (`*** stack smashing detected
***`) **avant** le `ret`. C'est précisément ce qui a bloqué le ret2win
contre `durci.exe` au TP15. Dans la décompilation de `securise.exe`, on le
retrouve sous la forme `___stack_chk_guard` / `___stack_chk_fail`
(section 1).

### 🎲 ASLR (Address Space Layout Randomization)

Le système charge le binaire, les bibliothèques et la pile à des adresses
**aléatoires** à chaque exécution. L'adresse de `win()` codée en dur dans la
charge (`0x00401648`) ne pointe alors plus au bon endroit : le saut part
dans le vide et le programme plante au lieu d'exécuter `win()`. Limite :
contournable si l'attaquant obtient une **fuite d'adresse** (information
leak) révélant la base réelle, à partir de laquelle il recalcule la bonne
valeur.

### 🚫 DEP / NX (Data Execution Prevention)

Les zones de données, dont la pile, sont marquées **non exécutables** : du
code machine injecté sur la pile ne peut pas être exécuté. Sans objet contre
*ce* ret2win précis — on ne saute pas vers du shellcode injecté, mais vers
`win()`, une fonction légitime déjà marquée exécutable. DEP protège contre
l'**injection de shellcode**, pas contre la **réutilisation de code
existant** (ret2win, et plus généralement ROP).

### ⚖️ Avantages / inconvénients face à la correction du code

| Aspect | Protections (ASLR / DEP / canari) | Correction du code (TP18) |
| --- | --- | --- |
| Ce que ça fait | gêne ou bloque l'**exploitation** d'un bug | retire le **bug** lui-même |
| Le bug | reste présent (plantage toujours possible) | disparaît à la racine |
| Mise en place | quasi gratuite (options de compilation / OS), aucune relecture | relecture + modification du source, faillible |
| Couverture | certaines classes d'attaques mémoire seulement | la faille précise visée |
| Contournable ? | oui (ROP contre DEP, fuite d'adresse contre ASLR) | non, si le bug est réellement retiré |
| Bugs non repérés | protègent quand même (filet de sécurité) | sans effet tant qu'on ne les a pas vus |
| Fuite du secret en RAM (TP11–TP13) | **non couverte** | corrigée par le `memset` |

**En résumé** : les protections sont un filet bon marché et automatique pour
les bugs qu'on n'a pas vus, mais elles ne réparent rien et se contournent ;
la correction du code retire le danger à la racine, mais dépend d'une revue
humaine faillible et ne couvre que ce qu'on a identifié. Les deux sont
complémentaires — développé dans la restitution.

## ✨ Bonus (désormais obligatoire)

En relisant `tp/securise.c` instruction par instruction (pas juste les deux TODO), deux points supplémentaires ont été corrigés :

1. Le code ne testait **pas** la valeur de retour de `fgets` : en cas d'échec de lecture (EOF, flux fermé), `buf` restait non initialisé et était quand même passé à `strcspn`/`printf` — un bug réel, distinct des deux TODO mais réel.
2. Suite à ça, le `memset(secret, ...)` ne s'exécutait que sur le chemin normal. Il s'exécute maintenant sur **tous** les chemins de sortie, corrigeant au passage une limite observée dans `securise.exe` lui-même (voir section 1).

Ajout demandé par le bonus — **validation de longueur explicite** : si `fgets` n'a trouvé aucune fin de ligne alors que le tampon est totalement rempli, l'entrée dépassait `sizeof(buf)` et a été tronquée silencieusement. On le détecte, on vide le reste de la ligne dans `stdin` (pour ne pas polluer une lecture suivante), et on affiche un message d'erreur clair :

**Vérifié sur le binaire compilé** (livrable `tp/securise_test.exe`) :
`securise.c` compilé avec `gcc` (`w64devkit`, GCC 16.2.0) via `gcc -m32
securise.c -o securise_test.exe`, sans erreur ni warning. Le binaire produit
est un PE32 **Intel 80386 (32 bits)**, même architecture que les binaires
fournis par le prof (`vulnerable.exe` / `securise.exe`).

Sur une entrée **nominale**, le binaire 32 bits livré se comporte
normalement (`Code recu : test`, puis `Fin normale du programme.`) :

![Binaire 32 bits livré, entrée nominale](captures/securise-test32-nominal.png)

Et sur une entrée de **plus de 63 caractères**, la validation de longueur du
bonus se déclenche :

![Message « entree trop longue » obtenu en exécutant le binaire compilé](captures/bonus-trop-long.png)

Code de la fonction durcie :

```c
static void traiter(void)
{
    char secret[32];
    char buf[64];
    size_t len;
    int c;

    strcpy(secret, "cle-temporaire-en-clair");
    printf("Entrez le code d'acces : ");
    fflush(stdout);

    if (fgets(buf, sizeof(buf), stdin) == NULL) {
        printf("Erreur de lecture.\n");
        memset(secret, 0, sizeof(secret));
        return;
    }

    len = strcspn(buf, "\r\n");

    if (buf[len] == '\0' && len == sizeof(buf) - 1) {
        while ((c = getchar()) != '\n' && c != EOF) { /* purge */ }
        printf("Erreur : entree trop longue (%zu caracteres max).\n",
               sizeof(buf) - 1);
        memset(secret, 0, sizeof(secret));
        return;
    }

    buf[len] = '\0';
    printf("Code recu : %s\n", buf);
    memset(secret, 0, sizeof(secret));
}
```

**Pourquoi "échouer proprement" fait partie du code sécurisé :** une entrée trop longue n'est pas un cas anormal à ignorer, c'est une entrée attendue qu'il faut *gérer*. La traiter silencieusement (tronquer sans le dire) cache un problème à l'utilisateur et, plus grave en sécurité, habitue le code à avaler des entrées hors contrat sans jamais le signaler — exactement le genre de permissivité qui, ailleurs dans la même base de code, se transforme en faille exploitable. Un message d'erreur explicite, une entrée
rejetée plutôt que coupée en silence, et un état interne remis à zéro (`secret` effacé même sur le chemin d'erreur) : c'est ça, échouer proprement.

## 💬 Réponse à la question de restitution

**Si vraiment forcé à n'en garder qu'un, je choisirais le code correct (TP18).** Raison décisive tirée de ce programme précis : il a **deux failles distinctes** — le débordement de tampon **et** le secret laissé en clair en mémoire. Les protections de TP15 (canari, ASLR, DEP) ne traitent que la première : le secret lu en RAM (TP11–TP13 : Cheat Engine, dump mémoire) passe entièrement à travers, aucune de ces protections ne le couvre. Le code correct, lui, retire les deux d'un coup (`fgets` borné pour le débordement, `memset` pour le secret). À quoi s'ajoute qu'un bug retiré à la source ne peut tout simplement plus être exploité, alors qu'une protection se contourne (ROP contre DEP, fuite d'adresse contre ASLR) tant que le bug est présent. C'est d'ailleurs le fil de TP15 lui-même, dont la restitution rappelle qu'« aucune protection ne répare le code » et renvoie à ce qu'il reste à corriger dans le source.

**Mais la bonne réponse est « les deux », pas substituables :** le code correct retire le danger qu'on a vu, mais la revue humaine est faillible — y compris la nôtre sur ce TP, où le `memset` conditionnel de `securise.exe` et l'absence de vérification du retour de `fgets` nous ont échappé à la première lecture, il a fallu redescendre en assembleur pour les voir. Les protections sont justement le filet pour les bugs qu'on n'a **pas** vus : elles neutralisent l'exploitation d'une classe entière de bugs mémoire même quand le bug a échappé à la relecture. Le code correct ferme les portes qu'on connaît ; les protections montent la garde devant celles qu'on a manquées. Les deux ensemble réduisent le risque bien plus que chacun seul — c'est pour ça qu'un choix forcé entre les deux est, par construction, un mauvais choix.
