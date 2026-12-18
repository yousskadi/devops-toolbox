# nftables : cheatsheet

Testé sur nftables v1.0.6 (Debian 12). Toutes les commandes demandent root.

## Les indispensables

```bash
nft list ruleset                         # tout voir
nft -a list chain inet lab input         # une chain, avec les handles
nft add table inet lab
nft add chain inet lab input '{ type filter hook input priority 0 ; policy accept ; }'
nft add rule inet lab input tcp dport 22 accept
nft delete rule inet lab input handle 7
nft delete table inet lab
```

## Par thème

### Lire

| Commande | Effet |
|---|---|
| `nft list ruleset` | Toutes les tables, chains et rules |
| `nft list tables` | Juste les noms des tables |
| `nft list table inet lab` | Une table |
| `nft list chain inet lab input` | Une chain |
| `nft -a list ...` | Ajoute les handles (`# handle N`) |

### Tables et chains

| Commande | Effet |
|---|---|
| `nft add table inet lab` | Crée une table (famille `inet` = IPv4 + IPv6) |
| `nft add chain inet lab input '{ type filter hook input priority 0 ; policy accept ; }'` | Chain de base, branchée sur le hook `input` |
| `nft add chain inet lab perso` | Chain normale, sans hook (reçoit seulement par `jump`) |
| `nft chain inet lab input '{ policy drop ; }'` | Change la policy d'une chain existante |
| `nft flush chain inet lab input` | Vide la chain, la garde |
| `nft delete chain inet lab perso` | Supprime une chain vide |
| `nft delete table inet lab` | Supprime la table et tout son contenu |

### Rules

| Commande | Effet |
|---|---|
| `nft add rule inet lab input <rule>` | Ajoute **en bas** |
| `nft insert rule inet lab input <rule>` | Ajoute **en haut** |
| `nft delete rule inet lab input handle N` | Supprime par handle |

### Critères et actions

| Morceau de rule | Sens |
|---|---|
| `tcp dport 8080` | TCP, port de destination 8080 |
| `udp dport 53` | UDP, port 53 |
| `ip saddr 10.0.0.5` | IPv4 source |
| `iifname "eth0"` | Interface d'entrée |
| `icmp type echo-request` | Ping IPv4 (ICMP n'a pas de port : on vise son type) |
| `icmpv6 type echo-request` | Ping IPv6 : `icmp` seul ne le couvre pas, même dans une table `inet` |
| `counter` | Compte paquets et octets, continue la lecture |
| `accept` | Laisse passer, fin de lecture |
| `drop` | Jette sans répondre, fin de lecture |
| `reject with tcp reset` | Refuse et prévient le client TCP |

## TIPS

- **Toujours lire avant d'écrire** : `nft list ruleset`. Docker, firewalld ou kube-proxy ont peut-être déjà des tables.
- **Une table à toi par usage** (`inet lab`, `inet monserveur`). Tu la supprimes d'un coup sans toucher aux autres.
- **`inet` par défaut** : une seule rule couvre IPv4 et IPv6.
- **Mettre `counter`** sur les rules en test. Un compteur à 0 prouve qu'aucun paquet n'atteint la rule.
- **Guillemets simples** autour de `{ ... ; }` dans bash.
- **`nft -a`** avant toute suppression : on supprime par handle.
- **Tester depuis une autre machine** (ici le client) : c'est le chemin réel de tes utilisateurs, interface réseau comprise.
- **Codes retour de curl** pour diagnostiquer : `28` = timeout (souvent un `drop`), `7` = refusé (souvent un `reject` ou un port fermé).
