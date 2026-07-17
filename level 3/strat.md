# Subnetting — Toutes les techniques de calcul expliquées en détail

> Ce cours reprend chaque technique de calcul avec le raisonnement complet, comme pour le block size. L'objectif : comprendre le "pourquoi" une fois, pour ensuite aller vite sans réfléchir.

---

## 1. Trouver le block size

### Le raisonnement

Un masque de sous-réseau, dans l'octet où il "coupe" (ni entièrement 255, ni entièrement 0), réserve certains bits pour le réseau et laisse le reste pour l'hôte. Le **block size** est la distance qui sépare le début d'un sous-réseau du suivant.

### Étape par étape

**Étape 1** : repère l'octet du masque qui n'est ni `255` (entièrement réseau) ni `0` (entièrement hôte). C'est cet octet qui contient la "coupure".

**Étape 2** : convertis ce nombre en binaire mentalement, ou utilise directement le tableau de correspondance (les 8 valeurs possibles ne changent jamais) :

| Bits réseau dans l'octet | Masque décimal | Binaire |
|---|---|---|
| 1 | 128 | 10000000 |
| 2 | 192 | 11000000 |
| 3 | 224 | 11100000 |
| 4 | 240 | 11110000 |
| 5 | 248 | 11111000 |
| 6 | 252 | 11111100 |
| 7 | 254 | 11111110 |
| 8 | 255 | 11111111 |

**Étape 3** : le block size, c'est simplement `256 - la valeur du masque`. Pourquoi 256 et pas 255 ? Parce qu'un octet peut prendre 256 valeurs différentes (de 0 à 255 inclus), donc c'est bien 256 la base de calcul, pas 255.

### Exemple complet

Masque `255.255.255.224` :
- L'octet coupé est le 4e (224, ni 0 ni 255)
- 224 correspond à 3 bits réseau (voir tableau)
- Block size = `256 - 224 = 32`

**Ce que ça signifie concrètement** : les sous-réseaux avancent par pas de 32 dans le 4e octet : 0, 32, 64, 96, 128, 160, 192, 224.

### ⚠️ Piège : block size ≠ toujours "nombre total d'IP du sous-réseau"

Quand le masque coupe **dans le 4e octet** (CIDR entre /24 et /32), le block size correspond bien au nombre total d'adresses du sous-réseau. Exemple : `/30` → block size 4 → le sous-réseau contient effectivement 4 adresses au total (réseau + 2 hôtes + broadcast).

Mais dès que le masque coupe **avant le 4e octet** (CIDR entre /1 et /23), le block size n'est plus que le **pas d'avancement dans l'octet coupé** — pas le nombre total d'IP du sous-réseau. Exemple : `/20` → block size 16 dans le 3e octet, mais le sous-réseau contient en réalité `2^(32-20) = 4096` adresses au total (le 4e octet entier est aussi hôte).

| Situation | Block size = nombre total d'IP du sous-réseau ? |
|---|---|
| CIDR entre /24 et /32 (coupure dans le dernier octet) | **Oui**, directement |
| CIDR entre /1 et /23 (coupure avant le dernier octet) | **Non** — le block size n'est que le pas dans l'octet coupé ; le nombre total d'IP se calcule avec `2^(32-CIDR)` |

---

## 2. Trouver le block size à partir d'un CIDR (sans passer par le masque décimal)

### Le raisonnement

Un CIDR (`/xx`) indique juste combien de bits, comptés depuis la gauche de l'adresse (32 bits au total), sont réservés au réseau. Il faut d'abord savoir dans quel octet cette limite tombe, puis appliquer la même logique qu'au point 1.

### Étape par étape

**Étape 1** : localise l'octet concerné selon des plages fixes :

| CIDR | Octet où tombe la coupure |
|---|---|
| /1 à /8 | 1er octet |
| /9 à /16 | 2e octet |
| /17 à /24 | 3e octet |
| /25 à /32 | 4e octet |

**Étape 2** : calcule combien de bits réseau tombent réellement dans cet octet (le reste, une fois les octets précédents entièrement comptés) :

`bits dans l'octet coupé = CIDR - (nombre d'octets entièrement réseau × 8)`

**Étape 3** : reporte-toi au tableau du point 1 pour obtenir le masque puis le block size.

### Exemple complet

`/20` :
- /20 est entre /17 et /24 → coupure dans le **3e octet**
- Bits dans cet octet : `20 - 16 = 4` (les deux premiers octets comptent pour 16 bits déjà)
- 4 bits réseau → masque 240 (voir tableau) → block size = `256-240 = 16`

---

## 3. Trouver l'adresse réseau d'une adresse IP donnée

### Le raisonnement

Chaque sous-réseau occupe une plage continue de `block size` adresses. L'adresse réseau est toujours **le multiple du block size immédiatement inférieur ou égal** à la valeur de l'octet de ton adresse — jamais le multiple supérieur, même si l'adresse en est plus proche.

### Étape par étape

**Étape 1** : calcule le block size (méthode 1 ou 2)

**Étape 2** : prends la valeur de l'octet de ton adresse qui correspond à l'octet coupé du masque

**Étape 3** : divise cette valeur par le block size

**Étape 4** : **garde uniquement la partie entière** de cette division (arrondi vers le bas, jamais vers le haut — c'est l'erreur la plus fréquente)

**Étape 5** : remultiplie ce nombre entier par le block size → tu obtiens l'adresse réseau

### Pourquoi on arrondit toujours vers le bas

Parce que chaque bloc "commence" à un multiple du block size et "contient" toutes les adresses jusqu'au multiple suivant (exclu). Une adresse comme 77, avec un block size de 16, ne peut appartenir qu'au bloc qui a déjà commencé avant elle (64), pas à celui qui commencera après (80) — même si 77 est numériquement plus proche de 80.

### Exemple complet

Adresse `192.168.50.77` avec masque `/28` (255.255.255.240) :
- Block size = 16
- Octet concerné = 77
- `77 ÷ 16 = 4,8125` → partie entière = **4**
- `4 × 16 = 64`
- Adresse réseau = **192.168.50.64**

---

## 4. Trouver l'adresse de broadcast

### Le raisonnement

Le broadcast est la **dernière** adresse du bloc, juste avant que le bloc suivant ne commence. Si un bloc fait `block size` adresses de large et commence à l'adresse réseau, alors le broadcast est à `block size - 1` positions après le début.

### Étape par étape

**Étape 1** : trouve l'adresse réseau (méthode 3)

**Étape 2** : ajoute `(block size - 1)` à l'octet de l'adresse réseau

### Exemple complet

Suite de l'exemple précédent : adresse réseau = 192.168.50.64, block size = 16

- Broadcast = `64 + (16-1) = 64 + 15 = 79`
- Broadcast = **192.168.50.79**

---

## 5. Trouver la plage d'hôtes utilisables

### Le raisonnement

Dans chaque bloc, la première et la dernière adresse sont réservées (réseau et broadcast). Tout ce qui est entre les deux est utilisable par des hôtes.

### Étape par étape

**Étape 1** : trouve l'adresse réseau

**Étape 2** : trouve le broadcast

**Étape 3** : la plage utilisable va de `(adresse réseau + 1)` à `(broadcast - 1)`

### Exemple complet

Réseau = 192.168.50.64, broadcast = 192.168.50.79
- Plage utilisable : **192.168.50.65 à 192.168.50.78**

---

## 6. Calculer le nombre d'hôtes utilisables dans un sous-réseau

### Le raisonnement

Le nombre total d'adresses possibles avec `n` bits est `2^n` (chaque bit peut valoir 0 ou 1, donc toutes les combinaisons possibles). On retire 2 adresses à ce total : celle qui sert de réseau (tous les bits hôte à 0) et celle qui sert de broadcast (tous les bits hôte à 1).

### Étape par étape

**Étape 1** : trouve le nombre de bits hôte restants : `bits hôte = 32 - CIDR`

**Étape 2** : applique la formule `hôtes utilisables = 2^(bits hôte) - 2`

### Exemple complet

Pour un `/26` :
- Bits hôte = `32 - 26 = 6`
- Hôtes utilisables = `2^6 - 2 = 64 - 2 = 62`

---

## 7. Calculer le nombre de sous-réseaux créés en empruntant des bits

### Le raisonnement

Chaque bit qu'on "emprunte" à la partie hôte pour l'ajouter à la partie réseau double le nombre de sous-réseaux possibles, car chaque bit supplémentaire peut prendre 2 valeurs (0 ou 1), multipliant par 2 les combinaisons possibles.

### Étape par étape

**Étape 1** : calcule le nombre de bits empruntés : `bits empruntés = nouveau CIDR - ancien CIDR`

**Étape 2** : applique la formule `sous-réseaux créés = 2^(bits empruntés)`

### Exemple complet

Un `/24` découpé en `/27` :
- Bits empruntés = `27 - 24 = 3`
- Sous-réseaux créés = `2^3 = 8`

---

## 8. Trouver le CIDR minimal pour satisfaire un nombre d'hôtes donné

### Le raisonnement

On cherche le plus petit nombre de bits hôte qui permet de couvrir le besoin, en utilisant la même formule que le point 6, mais à l'envers : on teste des valeurs de `n` jusqu'à ce que la capacité soit suffisante.

### Étape par étape

**Étape 1** : teste `n = 2, 3, 4...` dans la formule `2^n - 2 >= besoin`, en augmentant `n` jusqu'à ce que la condition soit vraie

**Étape 2** : une fois le bon `n` trouvé, calcule le CIDR : `CIDR = 32 - n`

### Exemple complet

Besoin de 60 hôtes :
- n=5 → 2⁵-2 = 30 → insuffisant
- n=6 → 2⁶-2 = 62 → suffisant ✅
- CIDR = `32 - 6 = 26` → **/26**

### Table directe pour aller plus vite (à mémoriser)

| Besoin hôtes max | Bits hôte (n) | CIDR |
|---|---|---|
| 2 | 2 | /30 |
| 6 | 3 | /29 |
| 14 | 4 | /28 |
| 30 | 5 | /27 |
| 62 | 6 | /26 |
| 126 | 7 | /25 |
| 254 | 8 | /24 |
| 510 | 9 | /23 |
| 1022 | 10 | /22 |

---

## 9. Trouver le CIDR minimal pour satisfaire un nombre de sous-réseaux donné

### Le raisonnement

Même logique que le point 8, mais on cherche cette fois le nombre de bits à **emprunter** (pas les bits hôte restants) pour obtenir suffisamment de sous-réseaux.

### Étape par étape

**Étape 1** : teste `n = 1, 2, 3...` dans `2^n >= besoin de sous-réseaux`, jusqu'à ce que ce soit vrai

**Étape 2** : nouveau CIDR = `ancien CIDR + n`

### Exemple complet

Besoin d'au moins 10 sous-réseaux depuis un `/24` :
- n=3 → 2³=8 → insuffisant
- n=4 → 2⁴=16 → suffisant ✅
- Nouveau CIDR = `24 + 4 = 28` → **/28**

---

## 10. VLSM — découper un réseau en sous-réseaux de tailles différentes

### Le raisonnement

Contrairement au découpage classique (tous les sous-réseaux de même taille), VLSM adapte la taille de chaque bloc au besoin réel. La difficulté principale est d'éviter que deux blocs se chevauchent, ce qui impose un ordre précis d'allocation.

### Étape par étape

**Étape 1** : liste tous les besoins en nombre d'hôtes, **du plus grand au plus petit**. C'est la règle la plus importante : allouer dans le désordre crée presque toujours des chevauchements ou du gaspillage d'alignement.

**Étape 2** : pour chaque besoin, trouve le CIDR minimal (méthode 8)

**Étape 3** : alloue les blocs dans l'ordre décroissant :
- Le premier bloc démarre à l'adresse de base du réseau global
- Chaque bloc suivant démarre juste après la fin (le broadcast + 1) du bloc précédent

**Étape 4** : pour connaître rapidement où démarre le bloc suivant, ajoute la **taille totale** du bloc précédent (pas juste le nombre d'hôtes utilisables, mais `2^bits hôte`, qui inclut réseau et broadcast) à son adresse de départ

### Exemple complet

Réseau de base `192.168.10.0/24`, besoins : 100, 50, 20, 2 hôtes

| Besoin | CIDR | Taille totale du bloc (2^bits hôte) | Adresse de départ | Adresse de fin |
|---|---|---|---|---|
| 100 | /25 (7 bits, 128 adresses) | 128 | 192.168.10.0 | 192.168.10.127 |
| 50 | /26 (6 bits, 64 adresses) | 64 | 192.168.10.128 (128+0) | 192.168.10.191 |
| 20 | /27 (5 bits, 32 adresses) | 32 | 192.168.10.192 (128+64) | 192.168.10.223 |
| 2 | /30 (2 bits, 4 adresses) | 4 | 192.168.10.224 (128+64+32) | 192.168.10.227 |

Remarque comment chaque adresse de départ = somme des tailles de tous les blocs précédents.

---

## 11. Sommarisation — regrouper plusieurs sous-réseaux contigus en une seule route

### Le raisonnement

C'est l'opération inverse du subnetting : au lieu de découper un grand bloc en petits, on regroupe plusieurs petits blocs **contigus** (qui se suivent sans trou) en un seul bloc plus grand, en retirant des bits au masque.

### Étape par étape

**Étape 1** : compte le nombre de blocs contigus à regrouper

**Étape 2** : trouve `n` tel que `2^n = nombre de blocs` (le nombre de blocs doit être une puissance de 2 pour que la sommarisation soit "propre")

**Étape 3** : nouveau CIDR = `ancien CIDR - n`

### Exemple complet

4 sous-réseaux /26 contigus (10.5.0.0/26, 10.5.0.64/26, 10.5.0.128/26, 10.5.0.192/26) :
- Nombre de blocs = 4
- `2^n = 4` → `n = 2`
- Nouveau CIDR = `26 - 2 = 24`
- Route sommarisée = **10.5.0.0/24**

---

## 12. Vérifier si une adresse donnée est une adresse de sous-réseau valide

### Le raisonnement

Une adresse ne peut être un début de sous-réseau que si elle correspond exactement à un multiple du block size — sinon, elle se trouve "au milieu" d'un bloc existant.

### Étape par étape

**Étape 1** : calcule le block size

**Étape 2** : vérifie si la valeur de l'octet concerné est un multiple exact du block size (division sans reste)

### Exemple complet

`192.168.1.100/26` : block size = 64. `100 ÷ 64` ne donne pas un nombre entier (1,5625) → **100 n'est pas une adresse de sous-réseau valide** pour un /26 (le bon sous-réseau serait 192.168.1.64/26).

---

## 13. Reconnaître rapidement une adresse privée (RFC 1918)

### Le raisonnement

Trois plages spécifiques sont réservées à l'usage privé et ne sont jamais routées sur Internet public. Les reconnaître rapidement évite de perdre du temps à calculer un range complet.

### Repères directs

| Plage complète | Comment la reconnaître d'un coup d'œil |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 1er octet = **10**, peu importe le reste |
| 172.16.0.0 – 172.31.255.255 | 1er octet = **172** ET 2e octet **entre 16 et 31** (attention, 172.32.x.x n'en fait PAS partie) |
| 192.168.0.0 – 192.168.255.255 | 1er octet = **192** ET 2e octet = **168** |

---

## 14. Comprendre /30 vs /31 sur un lien point-à-point

### Le raisonnement

Un lien point-à-point ne relie que deux équipements — il n'a donc besoin que de 2 adresses utilisables. Historiquement on utilisait un /30 (4 adresses totales, 2 utilisables après retrait réseau/broadcast), mais un /31 économise encore plus d'espace en supprimant le besoin d'une adresse réseau et broadcast séparées.

### Comparatif

| | /30 | /31 |
|---|---|---|
| Adresses totales | 4 | 2 |
| Adresses utilisables | 2 (les 2 du milieu) | 2 (les 2 seules adresses existantes) |
| Adresse réseau dédiée | Oui | Non |
| Adresse broadcast dédiée | Oui | Non |
| Norme | Classique | RFC 3021 |

### Exemple complet

`192.168.1.4/30` : réseau=.4, hôtes utilisables=.5 et .6, broadcast=.7 (4 adresses totales, 2 utilisables)

`192.168.1.4/31` : les 2 seules adresses (.4 et .5) sont toutes les deux utilisables directement, sans réseau ni broadcast séparé