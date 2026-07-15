# Port Security — Cours complet CCNA

## 1. Pourquoi Port Security existe

Sur un port d'accès standard, n'importe quel device branché physiquement peut communiquer sur le réseau sans restriction. **Port Security** limite les adresses MAC autorisées à envoyer du trafic sur un port de switch donné, empêchant :

- Le branchement non autorisé d'un device (PC personnel, switch/hub pirate pour multiplier les prises)
- Les attaques de type **MAC flooding** (saturation volontaire de la table MAC d'un switch pour le forcer à flooder tout le trafic, facilitant l'écoute réseau)
- L'usurpation d'adresse MAC dans une certaine mesure

> **Règle d'or** : Port Security s'active uniquement sur des **ports d'accès reliés à des hôtes finaux** (PC, imprimante, IP phone). Ne jamais l'activer sur un lien switch-to-switch (uplink/trunk) — le nombre de MAC vues y correspond à tous les devices en aval, ce qui casse tout le trafic derrière dès qu'un maximum bas est dépassé.

---

## 2. Les méthodes d'apprentissage des adresses MAC autorisées

| Méthode | Comportement | Survit à un reboot ? |
|---|---|---|
| **Static** | MAC configurée manuellement par l'administrateur | Oui (dans la config) |
| **Dynamic** | MAC apprise automatiquement à partir du trafic reçu | Non, perdue au reboot |
| **Sticky** | MAC apprise automatiquement ET ajoutée à la configuration running | Oui, si la config est sauvegardée (`copy running-config startup-config`) |

> **Sticky = le meilleur des deux mondes** : apprentissage automatique (comme Dynamic) + persistance (comme Static), à condition de sauvegarder la config.

---

## 3. Configuration — les commandes essentielles

### Prérequis

Le port doit être en mode **access** fixe (pas en négociation DTP) :

```
interface GigabitEthernet0/1
 switchport mode access
```

### Activation de base

```
switchport port-security
```

### Définir le nombre maximum de MAC autorisées

```
switchport port-security maximum <nombre>
```

- Valeur par défaut : **1**
- Peut être différencié par VLAN si un voice VLAN est configuré :

```
switchport port-security maximum <N> vlan access
switchport port-security maximum <N> vlan voice
```

### Activer l'apprentissage sticky

```
switchport port-security mac-address sticky
```

### Définir une MAC statique manuellement (alternative à sticky)

```
switchport port-security mac-address XXXX.XXXX.XXXX
```

### Définir le mode de violation

```
switchport port-security violation {protect | restrict | shutdown}
```

### Définir un délai de vieillissement (aging)

```
switchport port-security aging time <minutes>
switchport port-security aging type {absolute | inactivity}
```

---

## 4. Les trois modes de violation

| Mode | Trafic non autorisé | Port désactivé ? | Log / compteur |
|---|---|---|---|
| **Protect** | Bloqué silencieusement | Non | Aucun log |
| **Restrict** | Bloqué | Non | Log + compteur incrémenté (SNMP trap possible) |
| **Shutdown** (défaut) | Bloqué | Oui, passe en **err-disabled** | Log généré |

**Cas d'usage typiques** :
- **Protect** : limiter le nombre de MAC sans besoin de suivi (rarement utilisé en pratique, car aucune trace en cas de tentative)
- **Restrict** : environnements où on veut auditer/logger les tentatives sans couper le service
- **Shutdown** : environnements où la sécurité prime sur la disponibilité (bureaux, salles publiques) — c'est le mode recommandé et par défaut

---

## 5. Le vieillissement des adresses (aging)

Le port security peut faire "expirer" une MAC apprise dynamiquement ou en sticky après un certain temps, libérant une place dans le maximum autorisé.

| Type d'aging | Comportement |
|---|---|
| **Absolute** | La MAC expire après le délai fixé, peu importe si elle est encore active |
| **Inactivity** | La MAC expire seulement après une période **sans trafic** détecté |

> L'aging ne s'applique **pas** aux adresses MAC statiques configurées manuellement (`mac-address XXXX.XXXX.XXXX`), seulement aux dynamiques et sticky.

---

## 6. Vérification et troubleshooting

### Commandes de vérification à connaître

| Commande | Ce qu'elle affiche |
|---|---|
| `show port-security` | Vue globale : tous les ports avec port security actif, leur mode, MAC max/actuelles |
| `show port-security interface <int>` | Détail complet d'un port : mode de violation, MAC max, MAC actuelles, nombre de violations, statut |
| `show port-security address` | Liste de toutes les adresses MAC apprises/configurées sur tous les ports |

### Exemple de lecture de `show port-security interface`

```
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode              : Shutdown
Maximum MAC Addresses       : 1
Total MAC Addresses         : 1
Security Violation Count    : 0
```

Points à savoir interpréter :
- **Port Status "Secure-up"** = port actif et sécurisé normalement
- **Port Status "Secure-shutdown"** = port passé en err-disabled suite à une violation
- **Security Violation Count** = nombre de violations déjà enregistrées (utile pour Restrict/Protect où le port ne se coupe pas)

---

## 7. Récupération d'un port en err-disabled

### Méthode manuelle

```
interface GigabitEthernet0/1
 shutdown
 no shutdown
```

### Méthode automatique (recommandée en production)

```
errdisable recovery cause psecure-violation
errdisable recovery interval <secondes>
```

Cela permet au switch de retenter automatiquement de réactiver le port après un délai défini, sans intervention manuelle systématique.

---

## 8. Port Security et 802.1X (notion à connaître, pas à configurer)

**802.1X** est un protocole d'authentification plus robuste que Port Security, s'appuyant sur un serveur **RADIUS** pour valider l'identité d'un device (souvent via certificat ou identifiants) avant d'autoriser l'accès au réseau.

| | Port Security | 802.1X |
|---|---|---|
| Base de la restriction | Adresse MAC | Authentification (identifiants, certificat) |
| Niveau de sécurité | Basique (une MAC peut être usurpée) | Plus robuste |
| Complexité de mise en œuvre | Simple, locale au switch | Nécessite un serveur RADIUS externe |

> Pour le CCNA, il suffit de savoir que 802.1X existe comme alternative/complément plus sécurisé à Port Security — la configuration détaillée relève plutôt du CCNP Security.

---

## Points clés à retenir pour l'examen

- Port Security s'active uniquement sur des ports **access**, jamais sur un lien switch-to-switch
- 3 méthodes d'apprentissage : Static (manuel), Dynamic (auto, non persistant), Sticky (auto + persistant si sauvegardé)
- 3 modes de violation : **Protect** (silencieux) / **Restrict** (log, port reste up) / **Shutdown** (err-disabled, défaut)
- L'aging peut être **absolute** (délai fixe) ou **inactivity** (basé sur l'absence de trafic), et ne concerne pas les MAC statiques
- Commandes de vérification clés : `show port-security`, `show port-security interface`, `show port-security address`
- Un port err-disabled se récupère manuellement (`shutdown` / `no shutdown`) ou automatiquement (`errdisable recovery`)
- 802.1X est une alternative plus robuste basée sur l'authentification via RADIUS, à connaître conceptuellement seulement