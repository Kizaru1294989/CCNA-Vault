# IPv6 — Cours complet CCNA

## 1. Pourquoi IPv6 existe

IPv4 utilise des adresses sur 32 bits, offrant environ 4,3 milliards d'adresses possibles — un nombre insuffisant face à la croissance d'Internet et des objets connectés. **IPv6** utilise des adresses sur **128 bits**, offrant un espace d'adressage colossal (environ 340 undécillions d'adresses), suffisant pour ne plus jamais manquer d'adresses dans un futur prévisible.

---

## 2. Format d'une adresse IPv6

### Structure de base

Une adresse IPv6 fait 128 bits, écrite en **notation hexadécimale**, divisée en **8 groupes de 16 bits** (appelés "hextets"), séparés par des `:`.

Exemple complet (sans abréviation) :
```
2001:0db8:0000:0000:0000:ff00:0042:8329
```

### Règles d'abréviation

**Règle 1 — Suppression des zéros non significatifs** : dans chaque groupe, tu peux retirer les zéros de tête (mais pas les zéros au milieu ou à la fin d'un groupe).

```
0db8 → db8
0000 → 0
0042 → 42
```

**Règle 2 — Compression des groupes de zéros consécutifs** : une (et une seule) séquence de groupes entièrement à zéro peut être remplacée par `::` (double deux-points).

Application des deux règles à l'exemple :
```
2001:0db8:0000:0000:0000:ff00:0042:8329
→ 2001:db8:0:0:0:ff00:42:8329          (règle 1)
→ 2001:db8::ff00:42:8329                (règle 2)
```

> **Piège classique** : le `::` ne peut apparaître **qu'une seule fois** dans une adresse. S'il y a deux séquences de zéros séparées, tu ne peux compresser qu'une seule des deux (généralement la plus longue), sinon l'adresse devient ambiguë (impossible de savoir combien de groupes chaque `::` représente).

---

## 3. Les types d'adresses IPv6

### Vue d'ensemble

| Type | Équivalent IPv4 | Rôle |
|---|---|---|
| **Unicast Global** | Adresse publique | Adresse routable sur Internet |
| **Unicast Link-Local** | Aucun équivalent direct (proche de APIPA) | Communication locale sur le même lien uniquement |
| **Unique Local** | Adresse privée (RFC 1918) | Communication privée, non routée sur Internet |
| **Multicast** | Multicast IPv4 | Un-vers-plusieurs, un groupe de destinataires |
| **Anycast** | Aucun équivalent en IPv4 classique | Un-vers-le-plus-proche parmi plusieurs devices partageant la même adresse |

> **Important** : IPv6 n'a **pas d'adresse broadcast**. Ce rôle est remplacé par le **multicast**, plus efficace (seuls les devices intéressés traitent le trafic).

### Unicast Global (GUA — Global Unicast Address)

- Préfixe typique : `2000::/3` (toutes les adresses commençant par 2 ou 3)
- Routable sur Internet, équivalent d'une IP publique IPv4
- Structure généralement découpée en :
  - **Préfixe global de routage** (attribué par le FAI/registre)
  - **ID de sous-réseau**
  - **ID d'interface** (partie hôte)

### Link-Local (LLA — Link-Local Address)

- Préfixe fixe : `FE80::/10`
- **Générée automatiquement** sur chaque interface IPv6 activée, même sans configuration
- Utilisée uniquement pour la communication sur le **même lien physique** (jamais routée)
- Indispensable pour le fonctionnement de nombreux protocoles IPv6 (NDP, OSPFv3...)

### Unique Local (ULA — Unique Local Address)

- Préfixe : `FC00::/7` (en pratique, presque toujours `FD00::/8`)
- Équivalent des plages privées RFC 1918 en IPv4
- Non routée sur Internet public, utilisée pour la communication interne

### Multicast

- Préfixe : `FF00::/8`
- Un paquet envoyé à une adresse multicast est reçu par **tous les devices membres du groupe**
- Adresses multicast réservées importantes à connaître :

| Adresse | Signification |
|---|---|
| `FF02::1` | Tous les nœuds IPv6 du lien local (all-nodes) |
| `FF02::2` | Tous les routeurs IPv6 du lien local (all-routers) |
| `FF02::5` | Tous les routeurs OSPFv3 |
| `FF02::A` | Tous les routeurs EIGRP |

### Anycast

- Utilise le même format qu'une adresse unicast normale — ce qui la différencie, c'est qu'**elle est assignée à plusieurs devices**, et le trafic est routé vers le device le **plus proche** (au sens du routage)
- Usage typique : serveurs DNS distribués géographiquement

---

## 4. Attribution automatique d'adresses

### EUI-64 (Extended Unique Identifier)

Méthode permettant à un device de générer automatiquement la partie **ID d'interface** (64 derniers bits) de son adresse IPv6, à partir de son adresse MAC (48 bits).

**Processus** :
1. Prendre l'adresse MAC (48 bits), la couper en deux moitiés de 24 bits
2. Insérer `FFFE` au milieu (ajout de 16 bits) → obtention de 64 bits
3. Inverser le 7e bit (bit U/L — Universal/Local) du premier octet

**Exemple** :
```
MAC : 00:1A:2B:3C:4D:5E
→ Coupe en deux : 00:1A:2B | 3C:4D:5E
→ Insertion FFFE : 00:1A:2B:FF:FE:3C:4D:5E
→ Inversion du 7e bit du 1er octet (00 → 02)
→ ID d'interface : 021A:2BFF:FE3C:4D5E
```

### SLAAC (StateLess Address AutoConfiguration)

Mécanisme permettant à un device de configurer **automatiquement** son adresse IPv6, sans serveur DHCP :

1. Le device génère une adresse **link-local** (auto-générée dès l'activation d'IPv6)
2. Le device écoute les messages **RA (Router Advertisement)** envoyés périodiquement par le routeur local (via NDP)
3. Le RA contient le **préfixe réseau** à utiliser
4. Le device combine ce préfixe avec un ID d'interface (souvent généré via EUI-64, ou aléatoire pour la confidentialité) pour former son adresse **Unicast Global** complète

### DHCPv6

Contrairement à SLAAC, DHCPv6 nécessite un **serveur DHCPv6** dédié. Deux modes :

| Mode | Comportement |
|---|---|
| **Stateless DHCPv6** | Le device génère son adresse via SLAAC, mais récupère des infos complémentaires (DNS, domaine) via DHCPv6 |
| **Stateful DHCPv6** | Le serveur DHCPv6 attribue directement l'adresse complète, comme en DHCP IPv4 classique |

### Les flags M et O du Router Advertisement

Le RA contient deux indicateurs qui disent au device comment se configurer :

| Flag | Nom complet | Rôle |
|---|---|---|
| **M-flag** | Managed Address Configuration | Indique si le device doit utiliser DHCPv6 **stateful** pour obtenir son adresse complète |
| **O-flag** | Other Configuration | Indique si le device doit utiliser DHCPv6 **stateless** pour des infos complémentaires (DNS...), tout en gardant SLAAC pour l'adresse |

| M-flag | O-flag | Comportement résultant |
|---|---|---|
| 0 | 0 | SLAAC pur, aucune interaction DHCPv6 |
| 0 | 1 | SLAAC pour l'adresse + DHCPv6 stateless pour les infos complémentaires |
| 1 | (peu importe) | DHCPv6 stateful : adresse complète attribuée par le serveur |

> Quand M=1, le O-flag n'a plus d'importance : le mode stateful fournit déjà toute l'information nécessaire en une seule fois.

---

## 6. NDP (Neighbor Discovery Protocol)

NDP remplace plusieurs fonctions assurées par ARP et d'autres protocoles en IPv4, en s'appuyant sur des messages ICMPv6.

| Message NDP | Rôle | Équivalent IPv4 |
|---|---|---|
| **RS (Router Solicitation)** | Un device demande activement un routeur de lui envoyer ses infos | — |
| **RA (Router Advertisement)** | Le routeur annonce périodiquement (ou en réponse à un RS) le préfixe réseau et d'autres paramètres | — |
| **NS (Neighbor Solicitation)** | Demande de résolution d'adresse MAC à partir d'une adresse IPv6 (et détection de doublon d'adresse) | ARP Request |
| **NA (Neighbor Advertisement)** | Réponse à un NS, fournissant l'adresse MAC demandée | ARP Reply |
| **Redirect** | Le routeur informe un device d'un meilleur chemin disponible | ICMP Redirect (IPv4) |

> **DAD (Duplicate Address Detection)** : avant d'utiliser une adresse IPv6, un device envoie un NS pour vérifier qu'aucun autre device sur le lien n'utilise déjà cette même adresse, évitant les conflits.

![1784538486530](image/cours/1784538486530.png)
---

## 7. Comparaison rapide IPv4 vs IPv6

| Caractéristique | IPv4 | IPv6 |
|---|---|---|
| Taille d'adresse | 32 bits | 128 bits |
| Notation | Décimale pointée | Hexadécimale, séparée par `:` |
| Broadcast | Existe | N'existe pas (remplacé par multicast) |
| Configuration automatique | DHCP uniquement | SLAAC, DHCPv6 (stateless/stateful), ou statique |
| Résolution d'adresse | ARP | NDP (NS/NA) |
| Adresses privées | RFC 1918 | ULA (FC00::/7) |
| Fragmentation | Faite par les routeurs en chemin | Faite uniquement par la source (pas par les routeurs) |

---

## Points clés à retenir pour l'examen

- 128 bits, 8 groupes de 16 bits en hexadécimal, séparés par `:`
- Deux règles d'abréviation : suppression des zéros de tête, compression `::` (une seule fois par adresse)
- Pas de broadcast en IPv6, remplacé par multicast (`FF00::/8`)
- Link-local (`FE80::/10`) : générée automatiquement, jamais routée
- Unique Local (`FC00::/7`, souvent `FD00::/8`) : équivalent privé RFC 1918
- Unicast Global (`2000::/3`) : équivalent d'une adresse publique
- EUI-64 : génère l'ID d'interface à partir de la MAC (insertion FFFE + inversion du bit U/L)
- SLAAC : configuration automatique sans DHCP, via les Router Advertisements
- DHCPv6 : stateless (infos complémentaires) vs stateful (attribution complète)
- Flags du RA : M-flag=1 → DHCPv6 stateful (adresse complète) ; O-flag=1 seul → SLAAC + DHCPv6 stateless (infos complémentaires)
- NDP remplace ARP : RS/RA pour découvrir le routeur, NS/NA pour résoudre les adresses MAC (et DAD pour éviter les doublons)