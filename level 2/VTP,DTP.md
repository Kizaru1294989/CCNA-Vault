# VTP et DTP — Cours complet CCNA

## Introduction : pourquoi ces deux protocoles existent

Dans un réseau avec plusieurs switches et plusieurs VLANs, deux problématiques reviennent sans cesse :

1. **Comment former automatiquement un trunk entre deux switches** sans devoir taper `switchport mode trunk` manuellement sur chaque port ? → C'est le rôle de **DTP**.
2. **Comment garder la même base de VLANs synchronisée sur tous les switches** sans devoir recréer chaque VLAN sur chaque équipement à la main ? → C'est le rôle de **VTP**.

Les deux sont des protocoles **propriétaires Cisco**, souvent confondus car ils touchent tous les deux au monde des VLANs/trunks, mais ils ont des rôles complètement différents.

---

## 1. DTP — Dynamic Trunking Protocol

### Rôle

DTP négocie automatiquement si un lien entre deux switches doit devenir un **trunk** (transporte plusieurs VLANs) ou rester en mode **access** (un seul VLAN).

### Les modes de port

| Mode | Comportement |
|---|---|
| **Access** | Le port ne sera jamais trunk, quel que soit ce que dit l'autre côté |
| **Trunk** | Le port est trunk de façon permanente, indépendamment de DTP |
| **Dynamic Auto** | Le port attend passivement que l'autre côté propose de devenir trunk (ne prend jamais l'initiative) |
| **Dynamic Desirable** | Le port essaie activement de négocier un trunk avec l'autre côté |

### Table de résultats selon la combinaison des deux extrémités

| Switch A \ Switch B | Access | Trunk | Dynamic Auto | Dynamic Desirable |
|---|---|---|---|---|
| **Access** | Access | Erreur/incohérent | Access | Access |
| **Trunk** | Erreur/incohérent | Trunk | Trunk | Trunk |
| **Dynamic Auto** | Access | Trunk | **Access** (aucun des deux n'initie) | Trunk |
| **Dynamic Desirable** | Access | Trunk | Trunk | Trunk |

> **Point clé à retenir** : deux ports en **Dynamic Auto** des deux côtés restent en **Access**, car aucun des deux ne prend l'initiative de proposer le trunk. Il faut qu'au moins un côté soit en Desirable (ou Trunk fixe) pour que ça bascule.

### Pourquoi désactiver DTP en production

Laisser DTP actif (notamment en Dynamic Auto/Desirable) présente un risque de sécurité : un attaquant qui branche un équipement capable d'envoyer des trames DTP peut négocier un trunk avec le switch, et ainsi accéder à tous les VLANs qui y transitent (attaque de type VLAN hopping via négociation de trunk).

**Bonne pratique** :
- Sur les ports d'accès (utilisateurs finaux) : forcer `switchport mode access` et désactiver la négociation avec `switchport nonegotiate`
- Sur les ports trunk légitimes (entre switches) : forcer `switchport mode trunk` des deux côtés, avec également `switchport nonegotiate` pour ne plus envoyer de trames DTP inutiles

---

## 2. VTP — VLAN Trunking Protocol

### Rôle

VTP synchronise automatiquement la **base de données VLAN** (numéros et noms de VLANs) entre tous les switches d'un même **domaine VTP**, évitant de devoir créer chaque VLAN manuellement sur chaque switch.

> **Important** : VTP ne synchronise QUE les VLANs normal-range (1-1005). Les VLANs extended-range (1006-4094) ne sont jamais propagés par VTP.

### Les trois (quatre) modes VTP

| Mode | Peut créer/modifier/supprimer des VLANs localement ? | Envoie des updates VTP ? | Synchronise sa base avec les updates reçus ? |
|---|---|---|---|
| **Server** | Oui | Oui | Oui |
| **Client** | Non | Relaie les updates reçus | Oui |
| **Transparent** | Oui (mais localement seulement) | Relaie les updates sans les appliquer | Non |
| **Off** (VTPv3 uniquement) | Oui | Non, ignore tout trafic VTP | Non |

- **Server** : mode par défaut sur la plupart des switches Cisco. Peut créer/modifier/supprimer des VLANs, et ces changements sont propagés à tout le domaine.
- **Client** : ne peut pas modifier localement sa base VLAN — il reçoit uniquement les mises à jour venant d'un Server. Utile pour les switches d'accès qui n'ont pas besoin de gérer les VLANs eux-mêmes.
- **Transparent** : agit comme un simple relais de messages VTP vers les autres switches, mais garde sa propre base VLAN indépendante, modifiable localement. Souvent utilisé pour des switches ayant des besoins spécifiques (ex: VLANs extended-range).
- **Off** : ignore complètement le protocole VTP (n'envoie ni ne traite aucun message).

### Le revision number : le piège classique

Chaque switch en mode Server ou Client garde un **numéro de révision de configuration** qui s'incrémente à chaque changement de la base VLAN. Quand un switch reçoit un VTP update, il ne l'applique que si le **revision number reçu est supérieur** à celui qu'il possède déjà — peu importe le contenu réel de la base VLAN.

> **Incident classique** : un switch qu'on pensait "neuf" ou "de test", mais qui a en réalité un revision number élevé (suite à d'anciens tests), est connecté au réseau de production. Même en mode Client, même avec une base VLAN vide ou incomplète, il écrase la base VLAN de tous les autres switches Server/Client du domaine, provoquant une coupure massive.

**Bonnes pratiques pour éviter ce piège** :
- Toujours vérifier le revision number d'un switch avant de le connecter (`show vtp status`)
- Réinitialiser le revision number à 0 avant intégration : changer le domain name puis le remettre à l'identique (astuce classique), ou passer en mode Transparent puis repasser en Client/Server
- Privilégier VTPv3 qui inclut des mécanismes de protection supplémentaires (primary server désigné explicitement)

### Conditions requises pour que deux switches échangent des informations VTP

1. Être connectés par un lien **trunk** (VTP ne fonctionne pas sur un lien access)
2. Avoir le **même nom de domaine VTP** (`vtp domain`)
3. Avoir le **même mot de passe VTP** si configuré (`vtp password`)
4. Utiliser la **même version de VTP** (v1, v2, v3 — attention aux incompatibilités)

---

## 3. VTP vs DTP — Bien distinguer les deux

| | DTP | VTP |
|---|---|---|
| **Rôle** | Négocie si un lien devient trunk ou reste access | Synchronise la base de données VLAN entre switches |
| **Niveau d'action** | Port par port | Domaine entier |
| **Dépendance** | Fonctionne indépendamment de VTP | Nécessite un lien trunk déjà établi (donc dépend indirectement de DTP ou d'une config manuelle) |
| **Risque principal** | VLAN hopping via négociation de trunk non maîtrisée | Écrasement de la base VLAN via un revision number supérieur |
| **Bonne pratique** | Désactiver la négociation (`nonegotiate`) en production | Vérifier le revision number avant connexion, ou utiliser VTPv3 |

> **Moyen mnémotechnique** : **D**TP = **D**écide si le lien est trunk (niveau port). **V**TP = **V**ise à synchroniser les VLANs (niveau domaine).

---

## Points clés à retenir pour l'examen

- DTP négocie Trunk vs Access ; deux ports en Dynamic Auto des deux côtés restent en Access
- `switchport nonegotiate` désactive DTP — bonne pratique de sécurité
- VTP synchronise uniquement les VLANs normal-range (1-1005), jamais les extended-range (1006-4094)
- 4 modes VTP : Server (crée/modifie, propage), Client (reçoit seulement), Transparent (relaie sans appliquer, garde sa base locale), Off (ignore tout)
- Le revision number décide si un update VTP est appliqué, indépendamment du contenu réel de la base VLAN — c'est la cause classique d'incidents réseau
- VTP nécessite : lien trunk + même domaine + même mot de passe (si défini) + même version