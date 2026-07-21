# IPv6 — Tableau des types d'adresses

## Vue d'ensemble

| Type d'adresse | Préfixe | Plage complète | Exemple |
|---|---|---|---|
| **Unicast Global (GUA)** | `2000::/3` | 2000:: à 3FFF:ffff:... | 2001:db8:1234::1 |
| **Link-Local (LLA)** | `FE80::/10` | FE80:: à FEBF:ffff:... | FE80::1a2b:3cff:fe4d:5e6f |
| **Unique Local (ULA)** | `FC00::/7` (en pratique `FD00::/8`) | FC00:: à FDFF:ffff:... | FD12:3456:789a::1 |
| **Multicast** | `FF00::/8` | FF00:: à FFFF:ffff:... | FF02::1 |
| **Loopback** | `::1/128` | ::1 uniquement | ::1 |
| **Unspecified** | `::/128` | :: uniquement | :: |
| **Anycast** | (même format qu'unicast, pas de préfixe dédié) | — | Utilise une plage GUA ou ULA existante |

---

## Adresses multicast réservées à connaître

| Adresse | Signification |
|---|---|
| `FF02::1` | Tous les nœuds IPv6 du lien local (all-nodes) |
| `FF02::2` | Tous les routeurs IPv6 du lien local (all-routers) |
| `FF02::5` | Tous les routeurs OSPFv3 |
| `FF02::A` | Tous les routeurs EIGRP |

---

## Repères rapides pour reconnaître le type d'un coup d'œil

| Si l'adresse commence par... | C'est... |
|---|---|
| `FE80:` | Link-Local |
| `FC` ou `FD` | Unique Local (privée) |
| `FF` | Multicast |
| `2` ou `3` (1er caractère) | Unicast Global (publique) |
| `::1` | Loopback |