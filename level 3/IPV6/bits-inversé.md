# EUI-64 — Table d'inversion du bit U/L (7e bit)

## Stratégie

Le 7e bit (U/L) se trouve dans le **2e caractère hexadécimal** du premier octet de la MAC. Il suffit de remplacer ce caractère par sa paire dans le tableau ci-dessous — aucun autre chiffre de l'adresse ne change.

## Table de correspondance (fonctionne dans les deux sens)

| Chiffre | ↔ |
|---|---|
| 0 | 2 |
| 1 | 3 |
| 4 | 6 |
| 5 | 7 |
| 8 | A |
| 9 | B |
| C | E |
| D | F |

## Exemple

MAC `00:1A:2B:3C:4D:5E` → 1er octet `00` → 2e caractère `0` → devient `2` → `00` devient **`02`**

Reste de la MAC inchangé : `02:1A:2B:3C:4D:5E`, puis insertion de `FFFE` au milieu pour former l'ID d'interface EUI-64.