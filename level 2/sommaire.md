# Récapitulatif — Protocoles et mécanismes Couche 2 (CCNA)

## Vue d'ensemble

| Protocole / Mécanisme | Rôle | Propriétaire ou standard | Point clé à retenir |
|---|---|---|---|
| **802.1Q** | Tagging des VLANs sur les liens trunk | Standard IEEE | Remplace ISL (obsolète, propriétaire Cisco) |
| **Native VLAN** | VLAN dont les trames circulent sans tag sur un trunk | — | Changer la valeur par défaut (VLAN 1) pour la sécurité |
| **DTP** (Dynamic Trunking Protocol) | Négocie automatiquement si un lien devient trunk ou reste access | Propriétaire Cisco | À désactiver en prod (`nonegotiate`) pour éviter le VLAN hopping |
| **VTP** (VLAN Trunking Protocol) | Synchronise la base de données VLAN entre switches d'un domaine | Propriétaire Cisco | Attention au risque de revision number qui écrase la base VLAN |
| **STP** (802.1D) | Empêche les boucles niveau 2 en bloquant les liens redondants | Standard IEEE | Convergence lente (30-50 s) |
| **RSTP** (802.1w) | Version rapide de STP | Standard IEEE | Convergence en quelques secondes (proposal/agreement) |
| **PVST+ / Rapid PVST+** | Une instance STP/RSTP par VLAN | Propriétaire Cisco | Permet un chemin optimal différent par VLAN |
| **PortFast** | Saute les états listening/learning sur un port d'accès | Cisco (feature STP) | Uniquement sur ports reliés à des hôtes finaux, jamais entre switches |
| **BPDU Guard** | Désactive (err-disabled) un port PortFast recevant un BPDU | Cisco (feature STP) | Protection contre connexion accidentelle d'un switch |
| **Root Guard** | Empêche un port de devenir root port | Cisco (feature STP) | Préserve la position du root bridge actuel |
| **PAgP** (Port Aggregation Protocol) | Négocie la formation d'un EtherChannel | Propriétaire Cisco | Équivalent Cisco de LACP |
| **LACP** (Link Aggregation Control Protocol) | Négocie la formation d'un EtherChannel | Standard IEEE 802.3ad | Utilisable entre équipements multi-vendeurs |
| **Port Security** | Restreint les adresses MAC autorisées sur un port | Cisco | 3 modes de violation (voir ci-dessous) |

---

## Modes de violation Port Security (le triplet à ne pas confondre)

| Mode | Action sur trafic en violation | Port désactivé ? | Log / compteur |
|---|---|---|---|
| **Protect** | Bloqué silencieusement | Non | Aucun log |
| **Restrict** | Bloqué | Non | Log + compteur incrémenté |
| **Shutdown** (défaut) | Bloqué | Oui, err-disabled | Log généré |

---

## Cut-through vs Store-and-forward

| Méthode | Lecture avant forward | Vitesse | Vérification d'erreurs |
|---|---|---|---|
| **Cut-through** | Juste l'adresse MAC de destination | Rapide (faible latence) | Aucune |
| **Fragment-free** | Les 64 premiers octets | Intermédiaire | Partielle (filtre les collisions) |
| **Store-and-forward** | Trame entière | Plus lent | Complète (vérifie le FCS) |

---

## Confusions classiques à retenir

- **Cut-through** = rapide, pas de vérif / **Store-and-forward** = lent, vérif complète (FCS)
- **DTP** = négocie trunk vs access / **VTP** = synchronise la base VLAN
- **Shutdown** (err-disabled) vs **Restrict** (bloque + log) vs **Protect** (bloque silencieusement)