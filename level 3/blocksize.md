# Subnetting — La méthode, sans blabla

## La seule chose à connaître par cœur : les puissances de 2

```
2^1=2   2^2=4   2^3=8   2^4=16   2^5=32   2^6=64   2^7=128   2^8=256
```

**Règle unique pour le block size** : `block size = 2^(8 - nombre de bits réseau dans l'octet concerné)`

Pas besoin d'un tableau de masques décimaux séparé (128,192,224...) — juste les puissances de 2 que tu connais déjà.

---

## 1. Block size à partir d'un CIDR

**Stratégie** :
1. Découpe le CIDR en groupes de 8 (`/xx = 8+8+8+reste`)
2. Le "reste" = nombre de bits réseau dans l'octet concerné
3. Bits hôte restants dans cet octet = `8 - reste`
4. Block size = `2^(bits hôte restants)`

**Exemple** : `/27` → `8+8+8+3` → reste=3 → bits hôte=`8-3=5` → block size=`2^5=32`

**Exemple 2** : `/20` → `8+8+4` → reste=4 (dans le 3e octet) → bits hôte=`8-4=4` → block size=`2^4=16`

**Exemple 3** : `/25` → `8+8+8+1` → reste=1 → bits hôte=`8-1=7` → block size=`2^7=128`

---

## 1bis. Block size à partir d'un masque décimal (si jamais donné directement)

**Stratégie** : prends le chiffre du masque qui n'est ni 0 ni 255, fais 256 moins ce chiffre (équivalent au calcul du dessus, utile seulement si on te donne le masque décimal plutôt que le CIDR).

**Exemple** : `255.255.255.224` → `256-224=32`

---

## 2. Adresse réseau d'une IP

**Stratégie** : divise l'octet concerné par le block size, garde la partie entière, remultiplie.

**Exemple** : `192.168.50.77 /28` → block size 16 → `77÷16=4,8` → `4×16=64` → réseau = **192.168.50.64**

---

## 3. Adresse de broadcast

**Stratégie** : adresse réseau + (block size - 1)

**Exemple** : réseau 192.168.50.64, block size 16 → `64+15=79` → broadcast = **192.168.50.79**

---

## 4. Plage d'hôtes utilisables

**Stratégie** : (réseau + 1) jusqu'à (broadcast - 1)

**Exemple** : réseau .64, broadcast .79 → plage = **.65 à .78**

---

## 5. Nombre d’hôtes utilisables

**Stratégie** : `2^(32-CIDR) - 2`

**Exemple** : `/26` → `2^6-2 = 62`

---

## 6. Nombre de sous-réseaux créés

**Stratégie** : `2^(nouveau CIDR - ancien CIDR)`

**Exemple** : `/24` découpé en `/27` → `2^3=8` sous-réseaux

---

## 7. CIDR minimal pour X hôtes

**Stratégie** : teste `2^n-2 >= besoin`, augmente n jusqu'à ce que ça passe. CIDR = 32-n.

**Exemple** : besoin 60 → n=6 (`2^6-2=62`) → CIDR = `32-6=26` → **/26**

**Table directe** : 2→/30, 6→/29, 14→/28, 30→/27, 62→/26, 126→/25, 254→/24

---

## 8. CIDR minimal pour X sous-réseaux

**Stratégie** : teste `2^n >= besoin`, CIDR = ancien CIDR + n.

**Exemple** : besoin 10 sous-réseaux depuis /24 → n=4 (`2^4=16`) → CIDR = `24+4=28` → **/28**

---

## 9. VLSM

**Stratégie** : classe les besoins du plus grand au plus petit → trouve le CIDR de chacun (méthode 8) → alloue dans l'ordre, chaque bloc commence où finit le précédent (+1).

**Exemple** : base 192.168.10.0/24, besoins 100/50/20/2 hôtes

| Besoin | CIDR | Taille bloc | Départ |
|---|---|---|---|
| 100 | /25 | 128 | .0 |
| 50 | /26 | 64 | .128 |
| 20 | /27 | 32 | .192 |
| 2 | /30 | 4 | .224 |

---

## 10. Sommarisation

**Stratégie** : compte les blocs contigus → `2^n = nb blocs` → nouveau CIDR = ancien CIDR - n.

**Exemple** : 4 blocs /26 contigus → n=2 → nouveau CIDR = `26-2=24`

---

## 11. Adresse de sous-réseau valide ?

**Stratégie** : l'octet doit être un multiple exact du block size.

**Exemple** : `.100 /26` (block size 64) → `100÷64` pas entier → invalide (le bon serait .64)

---

## 12. Adresses privées RFC 1918

| Plage | Repère |
|---|---|
| 10.x.x.x | 1er octet = 10 |
| 172.16-31.x.x | 1er octet = 172, 2e entre 16 et 31 |
| 192.168.x.x | 1er octet = 192, 2e = 168 |

---

## 13. /30 vs /31

**Stratégie** : /30 = 4 adresses totales, 2 utilisables (réseau+broadcast séparés). /31 = 2 adresses totales, les 2 utilisables (pas de réseau/broadcast dédié, liens point-à-point uniquement).