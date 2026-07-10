# La Couche 1 — Physique (CCNA 200-301)

## 1. Rôle de la couche Physique

La couche 1 du modèle OSI s'occupe de la transmission de **bits bruts** (0/1) sur un support physique : tensions électriques (cuivre), impulsions lumineuses (fibre), ondes radio (Wi-Fi).

Points clés :
- Aucune notion d'adressage
- Aucune intelligence de routage ou de commutation
- Simple transport de signal d'un point A à un point B

---

## 2. Le câblage cuivre (UTP/STP)

### Structure

- 4 paires torsadées (twisted pair) = 8 fils au total
- La torsion réduit le **crosstalk** (diaphonie entre paires) et l'**EMI** (interférences électromagnétiques)
- **UTP** (Unshielded Twisted Pair) : sans blindage, le plus courant
- **STP** (Shielded Twisted Pair) : avec blindage métallique, pour environnements bruités (industriel, proximité de moteurs...)

### Catégories de câbles

| Catégorie | Débit max | Distance max | Usage |
|---|---|---|---|
| Cat5 | 100 Mbps | 100 m | Obsolète |
| Cat5e | 1 Gbps | 100 m | Encore répandu |
| Cat6 | 1 Gbps (10 Gbps à ~55 m) | 100 m | Standard actuel |
| Cat6a | 10 Gbps | 100 m | Datacenter |
| Cat7 / Cat8 | 10–40 Gbps | Distance réduite | Très haute performance |

> **Règle d'or CCNA** : 100 mètres = distance max pour tout câblage cuivre Ethernet standard, quelle que soit la catégorie.

### Types de câblage

| Type | Usage |
|---|---|
| **Droit (straight-through)** | Entre équipements différents (PC ↔ switch, switch ↔ routeur) |
| **Croisé (crossover)** | Entre équipements identiques (switch ↔ switch, PC ↔ PC) |
| **Rollover (console)** | Accès CLI via port console (tous les fils inversés pin 1↔8, 2↔7, etc.) |

**Auto-MDIX** : fonctionnalité présente sur les interfaces modernes qui détecte automatiquement le type de câble nécessaire, rendant crossover/straight-through interchangeables dans la majorité des cas.

### Connecteurs

- **RJ45** : le plus courant (Ethernet)
- **RJ11** : téléphonie

---

## 3. La fibre optique

### Principe

Transmission par lumière (LED ou laser) au lieu d'électricité :
- Immunisée à l'EMI
- Pas de risque d'étincelle (zones ATEX)
- Grandes distances, grande bande passante
- **Atténuation plus faible que le cuivre** sur la distance

### Monomode (SMF) vs Multimode (MMF)

| | Monomode (SMF) | Multimode (MMF) |
|---|---|---|
| Cœur | Fin (~9 microns) | Large (~50–62,5 microns) |
| Source lumière | Laser | LED |
| Distance | Très longue (100 km+) | Courte (~2 km max selon norme) |
| Coût | Plus cher | Moins cher |
| Phénomène limitant | — | Dispersion modale (plusieurs rayons rebondissent) |

### Connecteurs fibre

- **SC, LC** (LC = le plus courant en datacenter), **ST**, **MPO/MTP** (liens haute densité)

### Transceivers

- **SFP, SFP+, QSFP, QSFP+** : modules enfichables déterminant le type de connexion (cuivre/fibre), la distance et le débit
- Doivent être compatibles avec le port et le câble utilisés

---

## 4. Caractéristiques du signal

| Terme | Définition |
|---|---|
| **Bande passante (bandwidth)** | Capacité théorique maximale du lien |
| **Débit réel (throughput)** | Débit effectivement obtenu (souvent < bande passante) |
| **Goodput** | Débit utile réel, hors overhead protocolaire |
| **Latence** | Temps de transmission d'un point à un autre |
| **Atténuation** | Perte de signal avec la distance (plus marquée sur cuivre) |
| **Bruit / interférence** | EMI, RFI, crosstalk |

---

## 5. Duplex

- **Half-duplex** : un seul sens à la fois (comme un talkie-walkie), collisions possibles, lié historiquement à CSMA/CD
- **Full-duplex** : émission et réception simultanées, standard sur les switches modernes

> **Duplex mismatch** : un côté en half, l'autre en full → erreurs et grosse dégradation de performance. Classique de troubleshooting terrain et d'examen.

---

## 6. Multiplexage

Le multiplexage permet de faire transiter plusieurs signaux/communications sur un seul support physique.

### TDM (Time Division Multiplexing)

- Partage du support dans le **temps**
- Chaque signal utilise le support à tour de rôle, sur un slot fixe
- **Limite** : si un device n'a rien à transmettre pendant son tour, le slot est perdu (gaspillage)

### STDM (Statistical TDM)

- Variante du TDM où les slots sont alloués **dynamiquement** selon la demande réelle
- Un device inactif ne monopolise pas un slot inutilement → meilleure efficacité

### FDM (Frequency Division Multiplexing)

- Partage du support en plusieurs **bandes de fréquences** distinctes
- Chaque signal a sa bande dédiée, **tous transmis simultanément**
- Utilisé sur câble coaxial, radio, DSL

### WDM (Wavelength Division Multiplexing) — fibre optique

- Équivalent du FDM appliqué à la lumière : chaque signal a sa **longueur d'onde**, tous transmis simultanément sur la même fibre

**CWDM (Coarse WDM)**
- Peu de canaux (≤ 18)
- Espacement large entre longueurs d'onde
- Portée courte à moyenne (~80 km max)
- Moins cher

**DWDM (Dense WDM)**
- Beaucoup de canaux (40 à 160+)
- Espacement très fin, dans la bande compatible avec les amplificateurs optiques (EDFA)
- Portée longue (milliers de km, avec amplification en cascade)
- Plus cher

> **Résumé à retenir** : TDM = partage dans le temps (chacun son tour) / FDM et WDM = partage en simultané (chacun sa fréquence ou sa longueur d'onde). WDM est un cas particulier de FDM appliqué à la fibre optique.

---

## 7. Nomenclature Ethernet (IEEE)

Format : `Vitesse-BASE-Type`

| Norme | Débit | Support |
|---|---|---|
| 10BASE-T | 10 Mbps | Cuivre |
| 100BASE-TX | 100 Mbps (Fast Ethernet) | Cuivre |
| 1000BASE-T | 1 Gbps | Cuivre |
| 1000BASE-SX / LX | 1 Gbps | Fibre (SX = multimode courte distance, LX = longue distance) |
| 10GBASE-T | 10 Gbps | Cuivre (Cat6a minimum) |
| 10GBASE-SR / LR | 10 Gbps | Fibre (SR = multimode courte distance, LR = monomode longue distance) |

- **T** = twisted pair (cuivre)
- **S / L** = short / long range (fibre)

---

## 8. Troubleshooting couche 1

Causes fréquentes de problèmes physiques :

- Câble défectueux ou mal serti (mauvais pinout)
- Catégorie de câble insuffisante pour le débit voulu
- Duplex mismatch
- Distance dépassée (100 m cuivre)
- Transceiver incompatible (mono vs multimode, ou débit)
- Interférences EMI (moteurs, néons...)
- Port administrativement désactivé (`shutdown`)

### Les 3 états d'interface à connaître par cœur

| Statut interface | Ligne protocole | Signification |
|---|---|---|
| **Down** | Down | Problème **Layer 1** (câble débranché, pas de signal, port shutdown) |
| **Up** | Down | Problème **Layer 2** (mismatch d'encapsulation, absence de keepalives...) |
| **Up** | Up | Tout fonctionne correctement (L1 et L2 OK) |

---

## Points clés à retenir pour l'examen

- 100 m = distance max standard pour tout câblage cuivre Ethernet
- Cat6a minimum pour du 10GBASE-T sur 100 m complets
- Monomode = laser, longue distance, cœur fin, plus cher / Multimode = LED, courte distance, cœur large, moins cher
- TDM (temporel) ≠ FDM/WDM (fréquentiel/simultané) — ne pas confondre
- STDM = TDM avec allocation dynamique des slots (plus efficace que TDM classique)
- CWDM = peu de canaux, courte distance, moins cher / DWDM = beaucoup de canaux, longue distance, compatible amplification optique
- Rollover cable = accès console, tous les fils inversés
- Triplet d'états d'interface : down/down (L1), up/down (L2), up/up (OK)
- Duplex mismatch = cause fréquente de dégradation de performance