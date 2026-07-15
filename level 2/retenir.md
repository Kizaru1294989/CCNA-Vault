# Rappels — Points d'erreur QCM bilan couche 2

## Coûts STP (valeurs IEEE modernes)

| Bande passante | Coût STP |
|---|---|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

> Plus la bande passante est grande, plus le coût est petit. Ces 4 valeurs sont à connaître par cœur pour le calcul de coût cumulé (élection du Root Port).

---

## RSTP — Alternate Port vs Backup Port

| Rôle | Contexte | Distance conceptuelle |
|---|---|---|
| **Alternate Port** | Chemin de secours **vers le Root Bridge** si le Root Port actuel tombe | Cas fréquent — deux liens vers deux switches différents |
| **Backup Port** | Chemin de secours vers un segment **déjà couvert par un autre port Designated du même switch** | Cas rare — deux connexions vers le même segment (ex : via un hub, ou deux câbles vers le même switch voisin) |

> **Astuce mnémotechnique** : Alternate = alternative pour atteindre le **root** (loin). Backup = backup pour un segment **local** déjà couvert par soi-même (proche, redondance interne au switch).

---

## Statut

Domaine 2 — Couche 2 (STP inclus) : **validé** (34/35 au QCM bilan final).