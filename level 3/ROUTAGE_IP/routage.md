# Le routage IP — Cours complet CCNA

## 1. Le rôle d'un routeur

Un routeur transmet des paquets entre différents réseaux (différents sous-réseaux IP), en se basant sur l'**adresse IP de destination**. Contrairement à un switch qui travaille au niveau 2 (MAC), le routeur travaille au niveau 3 (IP).

Pour chaque paquet reçu, le routeur consulte sa **table de routage** pour déterminer par quelle interface et vers quel prochain saut (next-hop) envoyer le paquet.

---

## 2. La table de routage

### Contenu d'une entrée de route

Chaque entrée dans la table de routage contient typiquement :

- Le **réseau de destination** (adresse + masque, ou CIDR)
- La **distance administrative** (fiabilité de la source de la route)
- La **métrique** (coût du chemin, spécifique au protocole)
- L'**interface de sortie**
- L'**adresse du next-hop** (le prochain routeur sur le chemin)

### Comment une route arrive dans la table

| Source | Description |
|---|---|
| **Connected (C)** | Réseau directement connecté à une interface active du routeur |
| **Local (L)** | Adresse IP exacte de l'interface elle-même (host route /32) |
| **Static (S)** | Route configurée manuellement par l'administrateur |
| **Dynamique** | Apprise via un protocole de routage (OSPF, EIGRP, RIP, BGP...) |

---

## 3. La règle du "longest match" (correspondance la plus longue)

### Le principe

Quand plusieurs entrées de la table de routage pourraient correspondre à l'adresse de destination d'un paquet, le routeur choisit **toujours** l'entrée avec le **préfixe le plus long** (le masque le plus spécifique), pas la plus courte.

### Exemple

Un routeur a ces trois routes vers la même zone :
```
10.0.0.0/8    → via interface A
10.1.0.0/16   → via interface B
10.1.1.0/24   → via interface C
```

Un paquet destiné à `10.1.1.5` :
- Correspond aux 3 routes (elles couvrent toutes cette adresse)
- Mais la route `/24` est la plus **spécifique** (longest match) → **c'est elle qui est choisie**, via l'interface C

> **Règle d'or** : plus le préfixe (le `/xx`) est grand, plus la route est spécifique, plus elle est prioritaire dans le choix — indépendamment de la distance administrative ou de la métrique, qui n'interviennent **qu'en cas d'égalité de longueur de préfixe**.

---

## 4. La distance administrative (AD)

### Le rôle

Quand **plusieurs sources différentes** annoncent une route vers le **même réseau avec le même préfixe** (même longueur de masque), le routeur utilise la **distance administrative** pour décider laquelle croire. **Plus la valeur est basse, plus la source est fiable et prioritaire.**

### Table des distances administratives par défaut (à connaître par cœur)

| Source de la route | Distance administrative |
|---|---|
| Connected (directement connecté) | 0 |
| Static (route statique) | 1 |
| EIGRP (interne) | 90 |
| OSPF | 110 |
| RIP | 120 |
| EIGRP (externe) | 170 |
| Inconnue / inaccessible | 255 (jamais utilisée) |

> **Point important** : l'AD n'intervient **que si les préfixes sont de longueur identique**. Une route `/24` apprise en RIP (AD 120) sera **toujours préférée** à une route `/16` apprise en OSPF (AD 110) pour une même destination, à cause du longest match — l'AD ne sert qu'à départager des routes de même spécificité.

---

## 5. Les métriques

### Le rôle

Quand une **même source** (un seul protocole) propose **plusieurs chemins** vers une même destination avec la même longueur de préfixe, la métrique départage lequel est le "meilleur" selon les critères propres à ce protocole.

| Protocole | Métrique utilisée |
|---|---|
| RIP | Nombre de sauts (hop count) |
| OSPF | Coût cumulé (basé sur la bande passante) |
| EIGRP | Formule composite (bande passante, délai, etc.) |

> Les métriques de protocoles différents ne sont **jamais comparables entre elles** — un coût OSPF de 20 n'a aucun rapport avec un nombre de sauts RIP de 3. C'est justement pour ça que la distance administrative existe : pour départager des sources différentes de façon indépendante de leurs métriques internes.

---

## 6. Ordre de décision complet du routeur

Quand un routeur doit choisir quelle route utiliser pour un paquet, voici l'ordre exact des critères :

1. **Longest match** (préfixe le plus spécifique) — toujours en premier, sans exception
2. **Distance administrative** la plus basse (si plusieurs sources proposent le même préfixe exact)
3. **Métrique** la plus basse (si la même source propose plusieurs chemins vers le même préfixe exact)

---

## 7. Les routes statiques

### Syntaxe de base (IPv4)

```
ip route <réseau_destination> <masque> <next-hop ou interface de sortie>
```

Exemple :
```
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

### Types de routes statiques

| Type | Description |
|---|---|
| **Route statique standard** | Pointe vers l'adresse IP du next-hop |
| **Route statique directement connectée** | Pointe vers une interface de sortie locale (utile sur liens point-à-point) |
| **Route par défaut (default route)** | `0.0.0.0/0`, capture tout le trafic qui ne correspond à aucune autre route plus spécifique |
| **Route flottante (floating static route)** | Route statique de secours, configurée avec une AD plus élevée que la route principale, activée seulement si celle-ci disparaît |

### Exemple de route par défaut

```
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### Exemple de route flottante

```
ip route 192.168.20.0 255.255.255.0 10.0.0.3 200
```

Le `200` à la fin est l'AD manuellement assignée à cette route (plus élevée que l'AD par défaut de 1), donc elle ne sera utilisée **que si** la route statique principale (AD 1) ou dynamique disparaît.

---

## 8. Routes IPv6 statiques

Même logique, syntaxe légèrement différente :

```
ipv6 route <préfixe/longueur> <next-hop ou interface de sortie>
```

Exemple :
```
ipv6 route 2001:db8:20::/64 2001:db8:10::2
```

---

## 9. Recursive lookup vs route directement connectée

### Recursive lookup (route récursive)

Quand une route statique pointe vers une **adresse IP de next-hop** (pas une interface), le routeur doit faire une **recherche supplémentaire** dans sa table pour savoir par quelle interface physique atteindre ce next-hop. C'est ce qu'on appelle une recherche récursive — potentiellement plus lente car elle ajoute une étape de calcul.

### Route directement liée à une interface

Quand une route statique pointe directement vers une **interface de sortie** (courant sur les liens point-à-point comme les liaisons série), le routeur n'a pas besoin de cette recherche supplémentaire — plus rapide, mais uniquement viable sur des liens où il n'y a qu'un seul destinataire possible (pas sur un lien multi-accès comme Ethernet, où l'ambiguïté sur le destinataire final poserait problème).

---

## Points clés à retenir pour l'examen

- Le routeur travaille au niveau 3, se basant sur l'adresse IP de destination
- Ordre de décision : **longest match** → distance administrative → métrique
- AD par défaut à connaître : Connected=0, Static=1, EIGRP interne=90, OSPF=110, RIP=120
- Plus l'AD est basse, plus la source est fiable/prioritaire
- Les métriques ne sont comparables qu'entre routes d'un même protocole
- Route par défaut = `0.0.0.0/0` (IPv4), capture tout trafic sans correspondance plus spécifique
- Route flottante = route de secours avec AD volontairement augmentée
- Route pointant vers une IP de next-hop = recherche récursive ; route pointant vers une interface = pas de recherche récursive (mais réservé aux liens point-à-point)