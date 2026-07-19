# Subnetting, VLSM et CIDR — Cours complet CCNA

## 1. Rappel — Adressage IPv4

Une adresse IPv4 fait 32 bits, écrite en notation décimale pointée (4 octets de 8 bits séparés par des points), par exemple `192.168.1.10`.

Chaque adresse est divisée en deux parties :
- **Partie réseau (network)** : identifie le sous-réseau
- **Partie hôte (host)** : identifie un device précis dans ce sous-réseau

Le **masque de sous-réseau** détermine où se situe la frontière entre les deux parties.

---

## 2. La notation CIDR

**CIDR** (Classless Inter-Domain Routing) exprime le masque sous forme d'un nombre de bits à 1, noté après un `/`. Exemple : `192.168.1.0/24` signifie que les 24 premiers bits (3 premiers octets) sont la partie réseau.

### Table de correspondance masque / CIDR (à connaître par cœur)

| CIDR | Masque décimal | Octet concerné (binaire) |
|---|---|---|
| /24 | 255.255.255.0 | 00000000 |
| /25 | 255.255.255.128 | 10000000 |
| /26 | 255.255.255.192 | 11000000 |
| /27 | 255.255.255.224 | 11100000 |
| /28 | 255.255.255.240 | 11110000 |
| /29 | 255.255.255.248 | 11111000 |
| /30 | 255.255.255.252 | 11111100 |
| /31 | 255.255.255.254 | 11111110 (usage point-à-point, RFC 3021) |
| /32 | 255.255.255.255 | 11111111 (une seule adresse, hôte unique) |

> **Astuce pour retenir les valeurs de masque** : chaque bit à 1 supplémentaire ajoute une puissance de 2 décroissante à partir de 128 : 128, 192, 224, 240, 248, 252, 254, 255.

---

## 3. Classes d'adresses IPv4 (notion historique, encore testée)

| Classe | Plage du premier octet | Masque par défaut | Usage |
|---|---|---|---|
| A | 1 – 126 | /8 (255.0.0.0) | Très grands réseaux |
| B | 128 – 191 | /16 (255.255.0.0) | Réseaux moyens |
| C | 192 – 223 | /24 (255.255.255.0) | Petits réseaux |
| D | 224 – 239 | — | Multicast |
| E | 240 – 255 | — | Expérimental/réservé |

> Le CCNA moderne privilégie le raisonnement en CIDR (classless) plutôt que par classe, mais connaître les plages de classes reste utile pour identifier rapidement un type d'adresse.

### Adresses privées (RFC 1918) — à connaître par cœur

| Plage | Classe historique |
|---|---|
| 10.0.0.0 – 10.255.255.255 | A |
| 172.16.0.0 – 172.31.255.255 | B |
| 192.168.0.0 – 192.168.255.255 | C |

---

## 4. Calcul du nombre d'hôtes et de sous-réseaux

### Formules essentielles

- **Nombre d'adresses hôtes utilisables** dans un sous-réseau : `2^(nombre de bits hôte) - 2`
  (le -2 retire l'adresse réseau et l'adresse de broadcast)
- **Nombre de sous-réseaux créés** en empruntant des bits à la partie hôte : `2^(nombre de bits empruntés)`

### Exemple

Pour un `/26` (masque 255.255.255.192) :
- Bits hôte restants : 32 - 26 = 6 bits
- Adresses utilisables : 2⁶ - 2 = 64 - 2 = **62 hôtes utilisables**
- Taille totale du bloc : 2⁶ = **64 adresses** (incluant réseau et broadcast)

---

## 5. Identifier réseau, broadcast et plage d'hôtes

### Méthode du "bloc" (block size)

Le **block size** est la différence entre le dernier octet significatif du masque et 256. Exemple pour /26 (masque .192) : `256 - 192 = 64`.

Les sous-réseaux se succèdent alors par pas de 64 dans le troisième ou quatrième octet selon le cas :

| Sous-réseau | Adresse réseau | Première adresse hôte | Dernière adresse hôte | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.1.0 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

> **Méthode rapide pour l'examen** : identifier le block size, puis lister les multiples du block size dans l'octet concerné. L'adresse réseau est le multiple, le broadcast est le multiple suivant moins 1.

---

## 6. VLSM (Variable Length Subnet Masking)

### Le problème que VLSM résout

Le subnetting classique (**FLSM** — Fixed Length Subnet Masking) découpe un réseau en sous-réseaux de **taille identique**. Problème : si un site a besoin de 100 hôtes et un autre de seulement 4, découper tout en blocs égaux gaspille énormément d'adresses.

**VLSM** permet de découper un réseau en sous-réseaux de **tailles différentes**, adaptées aux besoins réels de chaque segment, en subdivisant successivement l'espace d'adressage.

### Méthode VLSM — étape par étape

1. **Lister les besoins** en nombre d'hôtes par sous-réseau, du **plus grand au plus petit**
2. Pour chaque besoin, déterminer le masque minimal qui couvre ce nombre d'hôtes (`2^n - 2 >= besoin`)
3. Allouer les blocs dans l'ordre décroissant de taille, en partant d'une adresse de base et en avançant séquentiellement
4. Vérifier qu'aucun chevauchement n'existe entre les blocs alloués

### Exemple concret

Réseau de base : `192.168.10.0/24`, besoins :
- Site A : 100 hôtes
- Site B : 50 hôtes
- Site C : 20 hôtes
- Liaison WAN point-à-point : 2 hôtes

| Besoin | Bits hôte nécessaires | Masque | Hôtes utilisables | Bloc alloué |
|---|---|---|---|---|
| Site A (100) | 7 bits (2⁷-2=126) | /25 | 126 | 192.168.10.0/25 |
| Site B (50) | 6 bits (2⁶-2=62) | /26 | 62 | 192.168.10.128/26 |
| Site C (20) | 5 bits (2⁵-2=30) | /27 | 30 | 192.168.10.192/27 |
| WAN (2) | 2 bits (2²-2=2) | /30 | 2 | 192.168.10.224/30 |

> **Point clé** : toujours traiter les besoins du plus grand au plus petit pour éviter le gaspillage et les chevauchements. C'est l'erreur la plus fréquente à l'examen : allouer dans le désordre.

---

## 7. Le lien /31 particulier (RFC 3021)

Un masque `/31` ne laisse aucun bit pour réseau/broadcast classique — il permet **2 adresses utilisables**, les deux servant d'adresses hôtes (pas d'adresse réseau ni de broadcast séparée). Usage : liaisons **point-à-point** (WAN, liens routeur-routeur), pour économiser des adresses sur ce type de lien où seulement 2 devices communiquent.

---

## 8. Récapitulatif express — Table CIDR complète avec calculs

| CIDR | Masque | Bits hôte | Hôtes utilisables | Block size |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 8 | 254 | 256 |
| /25 | 255.255.255.128 | 7 | 126 | 128 |
| /26 | 255.255.255.192 | 6 | 62 | 64 |
| /27 | 255.255.255.224 | 5 | 30 | 32 |
| /28 | 255.255.255.240 | 4 | 14 | 16 |
| /29 | 255.255.255.248 | 3 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 2 | 4 |
| /31 | 255.255.255.254 | 1 | 2 (usage spécial) | 2 |
| /32 | 255.255.255.255 | 0 | 1 (hôte unique) | 1 |

---

## Points clés à retenir pour l'examen

- CIDR = nombre de bits réseau ; connaître par cœur la table masque/CIDR (128, 192, 224, 240, 248, 252, 254, 255)
- Hôtes utilisables = `2^(bits hôte) - 2` (sauf /31 et /32, cas particuliers)
- Sous-réseaux créés = `2^(bits empruntés)`
- Block size = `256 - dernier octet significatif du masque` ; les sous-réseaux avancent par ce pas
- VLSM : toujours allouer du **plus grand besoin au plus petit**, pour éviter gaspillage et chevauchement
- /31 = liaisons point-à-point uniquement (2 adresses utilisables, sans réseau/broadcast dédié)
- Adresses privées RFC 1918 : 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16