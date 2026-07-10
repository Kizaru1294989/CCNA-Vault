# Le Spanning Tree Protocol (STP) — Cours complet CCNA

## 1. Pourquoi STP existe

### Le problème : les boucles de niveau 2

Dans un réseau switché, avoir des liens redondants entre switches est excellent pour la disponibilité (si un lien tombe, un autre prend le relais). Mais sans mécanisme de contrôle, ces liens redondants créent des **boucles de niveau 2**, qui provoquent :

- **Broadcast storms** : une trame broadcast est dupliquée à l'infini et sature la bande passante
- **Instabilité de la table MAC** : le switch voit la même adresse MAC arriver par plusieurs ports différents et met à jour sa table en boucle (MAC address table instability / flapping)
- **Copies multiples de trames** : un même paquet peut arriver plusieurs fois au destinataire, car il n'y a pas de TTL au niveau 2 comme il y en a un au niveau 3 (contrairement à IP, une trame Ethernet peut circuler indéfiniment dans une boucle)

### La solution : STP

Le **Spanning Tree Protocol** (IEEE 802.1D) construit une topologie logique sans boucle à partir d'une topologie physique redondante, en bloquant logiquement certains ports tout en gardant les liens physiquement actifs (pour basculer automatiquement en cas de panne).

> **Principe clé** : STP ne supprime pas la redondance physique, il désactive logiquement les chemins en trop pour qu'il n'existe qu'un seul chemin actif entre deux points à un instant T.

---

## 2. Les BPDU (Bridge Protocol Data Unit)

Les switches s'échangent des messages appelés **BPDU** pour communiquer les informations nécessaires à la construction de l'arbre STP (qui est root, quel coût, etc.).

Deux types principaux :
- **Configuration BPDU** : envoyé périodiquement (toutes les 2 secondes par défaut) par le Root Bridge et relayé par les autres switches, contient les infos de topologie
- **TCN (Topology Change Notification) BPDU** : envoyé quand un switch détecte un changement de topologie (port qui tombe ou qui monte)

Un BPDU contient notamment :
- Le **Root Bridge ID** annoncé
- Le **coût du chemin** vers ce root
- Le **Bridge ID** de l'émetteur
- L'**ID du port** émetteur

---

## 3. Le Bridge ID (BID)

Le Bridge ID sert à identifier chaque switch et à élire le Root Bridge. Il est composé de deux parties :

| Composant | Taille | Valeur par défaut |
|---|---|---|
| **Priorité de bridge** | 2 octets (16 bits) | 32768 |
| **Adresse MAC** | 6 octets | MAC du switch (souvent la MAC de la VLAN ou du backplane) |

- La priorité est configurable par incréments de **4096** (0, 4096, 8192, ... 61440)
- Avec **PVST+/Rapid PVST+** (Cisco), le Bridge ID inclut aussi un **Extended System ID** qui encode le numéro de VLAN dans les bits de poids faible de la priorité, permettant une instance STP par VLAN

---

## 4. Élection du Root Bridge

### Règle de l'élection

Tous les switches s'annoncent mutuellement via BPDU en prétendant être le Root Bridge au départ. La comparaison se fait sur le **Bridge ID le plus bas** :

1. **Priorité la plus basse** gagne en premier
2. En cas d'égalité de priorité, **l'adresse MAC la plus basse** départage

> **Astuce mnémotechnique** : "Lowest wins" — la priorité la plus basse et la MAC la plus basse l'emportent toujours en STP.

### Conséquence pratique

Par défaut, tous les switches ont la même priorité (32768), donc c'est **l'adresse MAC la plus basse** qui décide — souvent le switch le plus ancien, ce qui n'est PAS forcément le switch qu'on veut comme root dans le design réseau. D'où l'importance de **configurer manuellement la priorité** du switch qu'on veut voir devenir root (ex : `spanning-tree vlan 10 priority 4096` ou `spanning-tree vlan 10 root primary`).

---

## 5. Les rôles de port STP

Une fois le Root Bridge élu, chaque switch doit déterminer le rôle de chacun de ses ports.

| Rôle | Description | Où il se trouve |
|---|---|---|
| **Root Port (RP)** | Le port avec le **meilleur chemin** (coût le plus faible) vers le Root Bridge | Un seul par switch non-root (le Root Bridge n'a pas de Root Port) |
| **Designated Port (DP)** | Le port avec le meilleur chemin vers le root **pour un segment donné** | Un par segment réseau ; tous les ports du Root Bridge sont Designated |
| **Non-Designated / Blocking Port** | Port qui n'est ni Root ni Designated, bloqué pour éviter la boucle | Sur les liens redondants |

### Comment le coût de chemin est calculé

Le **coût cumulé** (path cost) est la somme des coûts de chaque lien traversé jusqu'au Root Bridge. Le coût par lien dépend de la bande passante (valeurs IEEE modernes) :

| Bande passante | Coût STP |
|---|---|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

### Critères de départage (dans l'ordre) pour élire Root Port / Designated Port

Quand plusieurs chemins sont à égalité de coût, STP départage dans cet ordre :

1. **Coût de chemin le plus bas** vers le root
2. **Bridge ID de l'émetteur le plus bas** (le switch voisin annonçant le BPDU)
3. **Port ID de l'émetteur le plus bas** (priorité de port + numéro de port)

---

## 6. Les états de port (802.1D classique)

Un port STP traverse plusieurs états avant d'atteindre le forwarding (sauf s'il reste bloqué) :

| État | Forward des données ? | Apprend les MAC ? | Reçoit/envoie BPDU ? | Durée typique |
|---|---|---|---|---|
| **Blocking** | Non | Non | Reçoit seulement | Indéfinie (jusqu'à changement de topologie) |
| **Listening** | Non | Non | Oui | 15 secondes |
| **Learning** | Non | Oui | Oui | 15 secondes |
| **Forwarding** | Oui | Oui | Oui | — |
| **Disabled** | Non | Non | Non | Port administrativement down |

> **Convergence 802.1D classique** : Blocking → Listening (15s) → Learning (15s) → Forwarding, plus le **Max Age** (20s) avant de détecter une perte du root. Total typique : **30 à 50 secondes**. C'est lent, d'où l'usage quasi systématique de RSTP aujourd'hui.

---

## 7. Les timers STP

| Timer | Valeur par défaut | Rôle |
|---|---|---|
| **Hello Time** | 2 secondes | Intervalle entre deux BPDU envoyés par le Root Bridge |
| **Forward Delay** | 15 secondes | Durée des états Listening et Learning (chacun) |
| **Max Age** | 20 secondes | Durée avant qu'un switch considère avoir perdu le contact avec le Root Bridge et déclenche un recalcul |

---

## 8. Les versions et types de STP

| Version | Norme | Caractéristique |
|---|---|---|
| **STP** (Common Spanning Tree) | 802.1D | Version originale, une seule instance pour tout le réseau, convergence lente |
| **PVST+** (Per-VLAN Spanning Tree +) | Propriétaire Cisco | Une instance STP **par VLAN**, permet un chemin actif différent selon le VLAN (meilleure utilisation des liens redondants) |
| **RSTP** (Rapid STP) | 802.1w | Convergence rapide (secondes), nouveaux rôles de port (Alternate, Backup), mécanisme proposal/agreement |
| **Rapid PVST+** | Propriétaire Cisco | RSTP appliqué par VLAN — **version la plus utilisée en entreprise aujourd'hui** |
| **MST** (Multiple Spanning Tree) | 802.1s | Regroupe plusieurs VLANs dans une même instance STP, pour limiter le nombre d'instances à gérer sur de gros réseaux avec beaucoup de VLANs |

> **Pour le CCNA** : Rapid PVST+ est la version que Cisco recommande et déploie par défaut sur ses switches modernes. Il faut connaître les différences conceptuelles entre STP classique, RSTP et PVST+/Rapid PVST+, mais MST reste un sujet plus en profondeur (davantage CCNP).

---

## 9. RSTP (802.1w) en détail

### Nouveaux rôles de port RSTP

RSTP ajoute deux nouveaux rôles par rapport à STP classique :

| Rôle RSTP | Description |
|---|---|
| **Root Port** | Identique à STP |
| **Designated Port** | Identique à STP |
| **Alternate Port** | Chemin de secours vers le Root Bridge si le Root Port actuel tombe — remplace instantanément le rôle de blocking classique mais reste prêt à basculer sans attendre le processus complet |
| **Backup Port** | Chemin de secours vers un segment déjà couvert par un autre port Designated du même switch (rare, cas de hub ou de liens multiples vers le même segment) |

### États de port simplifiés en RSTP

RSTP réduit à 3 états (au lieu de 5) :

| État RSTP | Équivalent 802.1D |
|---|---|
| **Discarding** | Regroupe Blocking + Listening + Disabled |
| **Learning** | Identique |
| **Forwarding** | Identique |

### Pourquoi RSTP est plus rapide

- Mécanisme de **proposal/agreement** entre switches voisins pour accélérer la transition vers forwarding sans attendre les timers classiques
- Notion d'**Edge Port** (équivalent PortFast) : un port connecté à un hôte final passe directement en forwarding
- Les **Alternate/Backup ports** permettent un basculement quasi immédiat en cas de défaillance, sans recalcul complet de l'arbre

---

## 10. Les mécanismes de protection STP (fonctionnalités Cisco)

| Mécanisme | Rôle | Où l'activer |
|---|---|---|
| **PortFast** | Le port saute directement en forwarding sans passer par listening/learning | Ports d'accès vers des hôtes finaux uniquement |
| **BPDU Guard** | Désactive (err-disabled) un port PortFast qui reçoit un BPDU | Ports d'accès, en complément de PortFast |
| **BPDU Filter** | Empêche l'envoi/la réception de BPDU sur un port | Usage plus rare, à manier avec précaution (peut créer des boucles non détectées) |
| **Root Guard** | Empêche un port de devenir Root Port, même s'il reçoit un BPDU supérieur | Ports vers des switches qui ne doivent jamais devenir root (ex : liens vers un site distant) |
| **Loop Guard** | Empêche un port bloqué de passer en forwarding s'il cesse de recevoir des BPDU (évite les boucles causées par une perte unidirectionnelle de BPDU) | Ports Root ou Alternate, notamment sur liens point-à-point |
| **UDLD** (UniDirectional Link Detection) | Détecte les liens unidirectionnels (un sens fonctionne, l'autre non), cause fréquente de boucles non détectées par STP seul | Fibre optique notamment |

---

## 11. Résumé du processus STP, étape par étape

1. **Élection du Root Bridge** : tous les switches comparent leur Bridge ID, le plus bas gagne
2. **Élection du Root Port** sur chaque switch non-root : le port avec le coût de chemin le plus bas vers le root
3. **Élection du Designated Port** sur chaque segment : le port avec le meilleur chemin vers le root pour ce segment (les ports du Root Bridge sont tous Designated)
4. **Blocage des ports restants** (Non-Designated) : tout port qui n'est ni Root ni Designated passe en Blocking pour éliminer la boucle
5. **Convergence** : chaque port évolue progressivement de Blocking (ou Discarding en RSTP) vers Forwarding, selon les timers (802.1D) ou les mécanismes rapides (RSTP)

---

## Points clés à retenir pour l'examen

- STP existe pour éliminer les boucles de niveau 2 tout en gardant la redondance physique
- Bridge ID = priorité (défaut 32768) + adresse MAC ; le plus bas gagne l'élection du Root Bridge
- Un seul Root Port par switch non-root ; un Designated Port par segment
- Coûts par défaut : 10 Mbps = 100, 100 Mbps = 19, 1 Gbps = 4, 10 Gbps = 2
- Ordre de départage : coût de chemin → Bridge ID émetteur → Port ID émetteur
- États 802.1D : Blocking → Listening → Learning → Forwarding (30-50s de convergence)
- RSTP (802.1w) : convergence en quelques secondes, ajoute Alternate et Backup port, états simplifiés en Discarding/Learning/Forwarding
- PVST+/Rapid PVST+ (Cisco) : une instance STP par VLAN ; Rapid PVST+ est la version standard déployée en entreprise
- PortFast + BPDU Guard : combo classique sur les ports d'accès
- Root Guard protège la position du root ; Loop Guard protège contre les pertes de BPDU unidirectionnelles