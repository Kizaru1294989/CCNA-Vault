# Trouver réseau et broadcast rapidement (sans division)

## La suite à connaître par cœur

```
128, 64, 32, 16, 8, 4, 2, 1
```

## Masque décimal = somme des n premiers chiffres de la suite

| Bits réseau dans l'octet | Calcul | Masque |
|---|---|---|
| 1 | 128 | 128 |
| 2 | 128+64 | 192 |
| 3 | 128+64+32 | 224 |
| 4 | 128+64+32+16 | 240 |
| 5 | 128+64+32+16+8 | 248 |
| 6 | 128+64+32+16+8+4 | 252 |
| 7 | 128+64+32+16+8+4+2 | 254 |
| 8 | 128+64+32+16+8+4+2+1 | 255 |

## Block size = 256 - masque (ou directement 2^(8-n))

---

## Méthode complète : trouver réseau + broadcast, en 5 étapes, sans aucune division

### Étape 1 — Block size
`2^(8 - bits réseau dans l'octet concerné)`

### Étape 2 — Identifier l'octet à traiter
Celui où tombe la coupure du CIDR.

### Étape 3 — Compter de block size en block size à partir de 0, jusqu'à dépasser la valeur de l'octet

### Étape 4 — Lire le résultat
- Dernier repère **avant** dépassement = adresse réseau
- Repère **suivant** - 1 = broadcast

### Étape 5 — Recoller avec les octets inchangés

---

## Exemple complet : 10.20.50.130 /26

1. `/26` = 8+8+8+2 → 2 bits → block size = `2^(8-2)=64`
2. Octet à traiter = le 4e (130)
3. Compte : `0, 64, 128, 192` (dépassé)
4. 130 est entre 128 et 192 → réseau = **128**, broadcast = `192-1=` **191**
5. Réseau = `10.20.50.128` / Broadcast = `10.20.50.191` / Hôtes utilisables = `10.20.50.129` à `10.20.50.190`