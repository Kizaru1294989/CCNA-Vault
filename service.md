# IP Services — Cours complet CCNA

## 1. NAT (Network Address Translation)

### Pourquoi NAT existe

Les adresses IPv4 publiques sont limitées. NAT permet à des réseaux privés (RFC 1918 : 10.x.x.x, 172.16-31.x.x, 192.168.x.x) de communiquer avec Internet en traduisant leurs adresses privées en adresses publiques routables, et inversement.

### Terminologie NAT (Cisco)

| Terme | Signification |
|---|---|
| **Inside local** | Adresse privée de l'hôte interne, avant traduction |
| **Inside global** | Adresse publique représentant cet hôte, après traduction |
| **Outside local** | Adresse (souvent privée ou telle que vue localement) d'un hôte externe |
| **Outside global** | Adresse publique réelle de l'hôte externe |

### Les trois types de NAT

| Type | Fonctionnement | Usage typique |
|---|---|---|
| **NAT statique** | Une adresse privée mappée en permanence sur une adresse publique spécifique, en 1-pour-1 | Rendre un serveur interne accessible depuis l'extérieur (ex: serveur web) |
| **NAT dynamique** | Un pool d'adresses publiques attribuées temporairement aux hôtes internes, premier arrivé premier servi, sans traduction de port | Nombre limité d'hôtes ayant besoin d'un accès simultané, avec assez d'adresses publiques dans le pool |
| **PAT (NAT overload)** | Plusieurs adresses privées partagent une seule adresse publique, distinguées par numéro de port | Cas le plus courant en entreprise/domicile : de nombreux hôtes internes, très peu d'adresses publiques disponibles |

> **PAT est la forme de NAT la plus utilisée en pratique**, car elle permet de faire sortir un nombre quasi illimité d'hôtes internes via une seule adresse IP publique.

### Commandes de base (Cisco IOS)

```
! NAT statique
ip nat inside source static <inside-local> <inside-global>

! NAT dynamique avec pool
ip nat pool MONPOOL <debut> <fin> netmask <masque>
ip nat inside source list <ACL> pool MONPOOL

! PAT (NAT overload)
ip nat inside source list <ACL> interface <interface-sortie> overload

! Marquer les interfaces
interface <int-interne>
 ip nat inside
interface <int-externe>
 ip nat outside
```

---

## 2. NTP (Network Time Protocol)

### Rôle

NTP synchronise l'horloge des équipements réseau avec une source de temps fiable et précise.

### Pourquoi c'est important

- **Corrélation d'événements** : sans horloges synchronisées, impossible de recouper les logs de plusieurs équipements lors d'un incident ou d'une attaque
- **Authentification et certificats** : certains mécanismes de sécurité dépendent d'une heure précise (validité de certificats, tokens)
- **Troubleshooting** : des timestamps cohérents facilitent grandement le diagnostic

### Fonctionnement de base

Un serveur NTP (souvent une source externe fiable, ou un serveur interne synchronisé sur une source externe) diffuse l'heure aux clients NTP, qui ajustent progressivement leur horloge locale pour converger vers l'heure de référence.

### Commande de base

```
ntp server <adresse-ip-serveur-ntp>
```

---

## 3. DHCP (Dynamic Host Configuration Protocol)

### Rôle

Attribue automatiquement une adresse IP et d'autres paramètres réseau (masque, passerelle, DNS) aux hôtes, évitant une configuration manuelle.

### Le processus DORA (DHCPv4)

| Étape | Message | Description |
|---|---|---|
| 1 | **Discover** | Le client diffuse (broadcast) une requête pour trouver un serveur DHCP |
| 2 | **Offer** | Un serveur propose une adresse IP disponible |
| 3 | **Request** | Le client demande formellement cette adresse spécifique |
| 4 | **Acknowledgment (ACK)** | Le serveur confirme l'attribution |

### DHCP Relay (IP Helper-Address)

Comme les requêtes DHCP sont diffusées en **broadcast**, elles ne traversent pas nativement les routeurs. Un **agent relais DHCP** transforme ce broadcast en unicast pour l'acheminer vers un serveur DHCP situé sur un autre sous-réseau.

```
interface <int-cote-client>
 ip helper-address <adresse-serveur-dhcp>
```

---

## 4. DNS (Domain Name System)

### Rôle

Traduit les noms de domaine lisibles (ex: `exemple.com`) en adresses IP utilisables par les équipements.

### Types d'enregistrements DNS essentiels pour le CCNA

| Type | Rôle |
|---|---|
| **A** | Associe un nom de domaine à une adresse **IPv4** |
| **AAAA** | Associe un nom de domaine à une adresse **IPv6** |
| **MX** | Indique le(s) serveur(s) de messagerie pour un domaine |
| **CNAME** | Alias d'un nom de domaine vers un autre nom de domaine |
| **NS** | Indique les serveurs de noms autoritaires pour un domaine |
| **PTR** | Résolution inverse (IP → nom de domaine) |

---

## 5. SNMP (Simple Network Management Protocol)

### Rôle

Permet la supervision et la gestion centralisée des équipements réseau : collecte de données de statut et de performance via des agents installés sur ces équipements.

### Composants clés

| Composant | Rôle |
|---|---|
| **Station de management (NMS)** | Le système central qui collecte et affiche les informations |
| **Agent SNMP** | Logiciel sur l'équipement géré, qui répond aux requêtes et peut envoyer des alertes |
| **MIB (Management Information Base)** | Base de données structurée décrivant les objets gérables sur un équipement |
| **Trap** | Notification **non sollicitée** envoyée par l'agent vers la station de management dès qu'un événement significatif survient (sans attendre une requête) |

### Les versions SNMP

| Version | Sécurité |
|---|---|
| **v1** | Community strings en clair, très faible sécurité |
| **v2c** | Amélioration fonctionnelle mais toujours community strings en clair |
| **v3** | Ajoute **authentification** et **chiffrement**, version recommandée aujourd'hui |

---

## 6. Syslog

### Rôle

Centralise la collecte des messages de journalisation générés par les équipements réseau, facilitant la surveillance et le troubleshooting depuis un point unique.

### Les niveaux de sévérité (0 à 7)

| Niveau | Nom | Signification |
|---|---|---|
| 0 | Emergency | Système inutilisable |
| 1 | Alert | Action immédiate requise |
| 2 | Critical | Conditions critiques |
| 3 | Error | Conditions d'erreur |
| 4 | Warning | Conditions d'avertissement |
| 5 | Notice | Événement normal mais significatif |
| 6 | Informational | Message purement informatif |
| 7 | Debug | Message de débogage détaillé |

> **Piège classique** : plus le chiffre est **bas**, plus la sévérité est **élevée**. Le niveau 0 (Emergency) est le plus critique, le niveau 7 (Debug) le moins critique.

### Commande de base

```
logging host <adresse-serveur-syslog>
logging trap <niveau>
```

---

## 7. QoS (Quality of Service)

### Rôle

Classe, priorise et gère le trafic réseau pour garantir que les applications critiques (voix, vidéo) reçoivent la bande passante et la faible latence nécessaires, même en cas de congestion.

### Les grandes étapes du QoS

| Étape | Rôle |
|---|---|
| **Classification** | Identifier à quel type appartient le trafic (voix, data, vidéo...) |
| **Marquage** | Étiqueter le paquet/trame avec une valeur de priorité (DSCP au niveau IP, CoS au niveau Ethernet), pour que les équipements suivants n'aient pas à réanalyser le trafic |
| **Mise en file d'attente (Queuing)** | Organiser le trafic dans différentes files selon sa priorité |
| **Mise en forme (Shaping)** | Lisser le débit du trafic pour respecter une limite, en retardant l'excédent |
| **Policing** | Limiter strictement le débit, en droppant l'excédent plutôt que de le retarder |

---

## 8. SSH vs Telnet

### Différence fondamentale

| | Telnet | SSH |
|---|---|---|
| Chiffrement | Aucun, tout circule en clair | Chiffrement complet de la session |
| Sécurité des identifiants | Mots de passe visibles en clair sur le réseau | Identifiants protégés |
| Usage recommandé | Environnements de lab isolés uniquement | Standard en production |

> **SSH doit systématiquement remplacer Telnet en production.** Telnet ne subsiste que sur du matériel très ancien ne supportant pas SSH, ou dans des environnements de test totalement isolés.

### Commandes de base pour activer SSH

```
hostname <nom>
ip domain-name <domaine>
crypto key generate rsa
username <user> secret <password>
line vty 0 4
 transport input ssh
 login local
```

---

## Points clés à retenir pour l'examen

- NAT statique = 1-pour-1 fixe / NAT dynamique = pool sans port / PAT = partage d'une IP via les ports (le plus courant)
- NTP synchronise les horloges, essentiel pour corréler les logs entre équipements
- DHCP suit le processus DORA (Discover, Offer, Request, Acknowledgment) ; ip helper-address relaie les requêtes vers un autre sous-réseau
- DNS : A = IPv4, AAAA = IPv6, MX = mail, CNAME = alias
- SNMP : trap = notification non sollicitée envoyée par l'agent ; SNMPv3 = authentification + chiffrement
- Syslog : sévérité 0 (Emergency, le plus grave) à 7 (Debug, le moins grave) — chiffre bas = gravité élevée
- QoS : classification/marquage en premier, puis queuing/shaping/policing pour gérer le trafic
- SSH chiffre toute la session, Telnet transmet tout en clair — SSH doit toujours être préféré en production