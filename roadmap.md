# Sommaire complet — CCNA 200-301

> Basé sur les 6 domaines officiels de l'examen Cisco CCNA 200-301, avec leur pondération approximative.

---

## Domaine 1 — Network Fundamentals (~20%)

### Couche 1 — Physique ✅ (déjà vu)
- Rôle de la couche physique, transmission de bits
- Câblage cuivre (UTP/STP, catégories, distances)
- Fibre optique (monomode/multimode, connecteurs, transceivers)
- Multiplexage (TDM, STDM, FDM, WDM/CWDM/DWDM)
- Duplex (half/full)
- Nomenclature Ethernet (10BASE-T, 1000BASE-SX, etc.)
- Troubleshooting couche 1, états d'interface

### Couche 2 — Liaison de données (en cours)
- Switching (table MAC, méthodes de forwarding)
- VLANs, trunking (802.1Q, native VLAN, DTP)
- VTP
- STP / RSTP / PVST+ / MST ✅ (déjà vu)
- EtherChannel (PAgP/LACP)
- Port Security

### Composants réseau
- Rôle des routeurs, switches (L2/L3), firewalls, access points, contrôleurs WLAN
- Topologies réseau (spine-leaf, three-tier, collapsed core)
- Architecture cloud (on-premises, hybride, laaS/PaaS/SaaS notions de base)

### Caractéristiques du trafic réseau
- Bande passante, débit, latence, jitter, goodput

### Modèles OSI et TCP/IP
- Les 7 couches OSI vs les 4 couches TCP/IP
- Encapsulation/désencapsulation

---

## Domaine 2 — Network Access (~20%)

### VLANs et Trunking (approfondissement)
- Voice VLAN
- Inter-VLAN routing (router-on-a-stick, SVI sur switch L3)

### EtherChannel (approfondissement)
- Load balancing algorithms (src-mac, dst-ip, etc.)

### Wireless (nouveauté majeure vs anciennes certifs)
- Architecture Wi-Fi : AP autonome vs AP léger (WLC)
- Bandes de fréquence (2.4 GHz, 5 GHz, 6 GHz)
- Normes 802.11 (a/b/g/n/ac/ax = Wi-Fi 4/5/6)
- SSID, sécurité Wi-Fi (WPA2, WPA3)
- Composants : WLC, AP, antennes

---

## Domaine 3 — IP Connectivity (~25%, le plus gros domaine)

### Adressage IPv4
- Classes, notation CIDR, subnetting, VLSM
- Adresses privées/publiques, broadcast, réseau

### Adressage IPv6
- Format, abréviation, types d'adresses (unicast global, link-local, multicast)
- EUI-64, SLAAC, DHCPv6
- NDP (Neighbor Discovery Protocol)

### Routage IP
- Fonctionnement du routage (table de routage, longest match)
- Routes statiques (IPv4 et IPv6)
- **Routage dynamique** :
  - OSPF (single-area) : voisinage, DR/BDR, LSA de base, métriques
  - Notions de EIGRP, RIP (survol, moins creusé que OSPF)
- Administrative distance, métriques

### First Hop Redundancy Protocols (FHRP)
- HSRP, VRRP, GLBP (notions de base)

---

## Domaine 4 — IP Services (~10%)

- **NAT** : NAT statique, dynamique, PAT (overload)
- **NTP** : synchronisation horaire
- **DHCP et DNS** : fonctionnement, rôle serveur/relais
- **SNMP** : supervision réseau (notions de base)
- **Syslog** : niveaux de sévérité, centralisation des logs
- **QoS** : notions de base (classification, marquage, priorité)
- **SSH vs Telnet** : accès sécurisé aux équipements

---

## Domaine 5 — Security Fundamentals (~15%)

### Concepts de sécurité de base
- CIA triad (Confidentialité, Intégrité, Disponibilité)
- Types de menaces courantes

### Sécurité des accès
- AAA (Authentication, Authorization, Accounting)
- Local vs serveur externe (RADIUS/TACACS+, notions de base)

### VPN
- Site-to-site vs client VPN (concepts de base)

### Sécurité couche 2 (déjà vu en partie)
- Port Security ✅
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- STP protections (BPDU Guard, Root Guard) ✅

### Wireless Security
- WPA2/WPA3, authentification 802.1X (notions de base)

### ACL (Access Control Lists)
- Standard vs étendues
- Logique de traitement (top-down, implicit deny)
- Placement des ACL (proche source vs destination)

---

## Domaine 6 — Automation and Programmability (~10%)

- Différence automatisation traditionnelle (CLI) vs automatisation moderne
- **API REST** : concepts de base, méthodes HTTP (GET/POST/PUT/DELETE)
- **Formats de données** : JSON, XML, YAML (savoir lire/interpréter du JSON notamment)
- **Outils d'automatisation** : Ansible, Puppet, Chef (rôle général, différences agent/agentless)
- **Architecture SDN** : plan de contrôle vs plan de données, séparation control plane/data plane
- Contrôleurs (Cisco DNA Center, notions de base)

---

## Ce qu'on a déjà couvert en détail

| Sujet | Statut |
|---|---|
| Couche 1 (câblage, fibre, multiplexage) | ✅ Cours + QCM validés |
| Switching de base (table MAC, forwarding) | ✅ Vu |
| VLANs, trunking, native VLAN, DTP | ✅ Vu |
| VTP | ✅ Vu |
| STP complet (élection, rôles, coûts, RSTP, protections) | ✅ Cours + QCM validés (28/30) |
| EtherChannel | ⚠️ Vu rapidement, pas encore creusé en profondeur |
| Port Security | ✅ Vu |

## Prochaines étapes suggérées

1. **Finir la couche 2** : EtherChannel en détail (load balancing, configuration, troubleshooting)
2. **Wireless** : sujet assez nouveau et spécifique au 200-301, à ne pas négliger
3. **IP Connectivity** : le plus gros morceau de l'examen (25%), notamment subnetting/VLSM et OSPF
4. **Security Fundamentals** : ACL, DHCP Snooping, DAI, AAA
5. **Automation** : plus léger mais présent, notamment lecture de JSON et concepts SDN

---

*Ce sommaire suit la structure officielle de l'examen Cisco CCNA 200-301. Les pourcentages sont indicatifs et donnés par Cisco pour guider la répartition du temps de révision.*