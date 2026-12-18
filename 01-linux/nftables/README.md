# nftables

> Le pare-feu du noyau Linux : il décide, paquet par paquet, ce qui entre, sort ou traverse une machine.

nftables remplace iptables depuis 2014 (noyau 3.13). Debian 10+ et RHEL 8+ l'utilisent par défaut. Une seule commande, `nft`, gère tout.

## Quand l'utiliser (et quand ne pas l'utiliser)

- **Oui** : protéger un serveur (n'ouvrir que SSH et HTTPS), faire du NAT sur une passerelle, bloquer une liste d'IP.
- **Oui, en lecture** : comprendre ce que Docker, kube-proxy ou firewalld écrivent dans le noyau.
- **Non** à la main sur une machine gérée par un outil (firewalld, ufw, Docker) : l'outil réécrit ses tables et efface tes modifications.
- **Non** dans le cloud pour filtrer entre machines : les Security Groups AWS jouent ce rôle en amont.

## Concepts clés

Une analogie : nftables est un immeuble de bureaux.

- La **table** est un étage. Elle range des chains. Elle n'a aucun effet seule.
- La **chain** est un guichet. Une chain de base est branchée sur un **hook** (un point de passage des paquets dans le noyau).
- La **rule** est une consigne affichée au guichet : « si le paquet va au port 8080, refuse-le ».
- La **policy** est la consigne par défaut quand aucune rule ne décide.

```mermaid
flowchart TD
  T["table inet lab<br/>(famille inet = IPv4 + IPv6)"] --> C["chain input<br/>type filter, hook input, priority 0<br/>policy accept"]
  C --> R1["rule 1 : tcp dport 22 accept"]
  C --> R2["rule 2 : tcp dport 8080 drop"]
  C --> P["aucune rule ne décide → policy"]
```

| Concept | En une phrase |
|---|---|
| **Famille** | Le type de trafic que voit la table : `ip` (IPv4), `ip6`, `inet` (les deux), `arp`, `bridge`, `netdev`. Prends `inet` par défaut. |
| **Table** | Un conteneur de chains, sans priorité ni ordre. Tu en crées autant que tu veux. |
| **Chain de base** | Une chain avec `type`, `hook` et `priority` : le noyau lui envoie les paquets. |
| **Chain normale** | Une chain sans hook : elle ne reçoit rien, sauf si une rule y saute (`jump`). Sert à ranger les règles. |
| **Hook** | Le point de passage : `prerouting`, `input`, `forward`, `output`, `postrouting`. |
| **Priority** | L'ordre quand plusieurs chains sont sur le même hook. Plus petit = passe avant. `filter` vaut `0`. |
| **Policy** | Le verdict par défaut de la chain : `accept` ou `drop`. |
| **Rule** | Des critères (`tcp dport 8080`) puis des actions (`counter`, `drop`). Lue de haut en bas. |
| **Verdict** | L'action qui termine la lecture : `accept`, `drop`, `reject`. |
| **Handle** | Le numéro unique d'une rule. Sert à la supprimer ou à insérer à côté. |

### Le chemin d'un paquet : les hooks

```mermaid
flowchart LR
  IN((réseau)) --> PRE[prerouting]
  PRE --> ROUTE{pour moi ?}
  ROUTE -- oui --> INPUT[input] --> APP[processus local]
  ROUTE -- non --> FWD[forward] --> POST[postrouting]
  APP --> OUT[output] --> POST
  POST --> OUT2((réseau))
```

- Un serveur web qui reçoit une requête : `prerouting` puis `input`.
- Sa réponse : `output` puis `postrouting`.
- Un routeur ou un nœud Kubernetes qui fait passer un paquet vers un pod : `prerouting`, `forward`, `postrouting`.

### Comment une chain lit ses rules

1. Le paquet arrive au hook. Le noyau le donne à la chain.
2. La chain teste les rules de haut en bas.
3. Le premier verdict (`accept`, `drop`, `reject`) arrête la lecture.
4. Une rule sans verdict (`counter` seul) laisse passer à la suivante.
5. Aucune rule n'a décidé : la policy s'applique.

L'ordre compte : un `accept` placé avant un `drop` sur le même port gagne.

### drop ou reject

| | `drop` | `reject` |
|---|---|---|
| Ce que fait le serveur | Jette le paquet sans répondre | Répond « refusé » (TCP reset ou ICMP) |
| Ce que voit le client | Il attend jusqu'au timeout (`curl` code 28) | Échec immédiat (`curl` code 7) |
| Usage | Face à Internet : ne rien révéler | En interne : l'erreur est claire et rapide |

### ICMP n'a pas de port

Les ports existent dans TCP et UDP : ils désignent le programme destinataire. ICMP transporte des messages de contrôle du réseau, sans programme destinataire, donc sans port. On le filtre par son **type** : `echo-request` (8) pour la demande de ping, `echo-reply` (0) pour la réponse.

Dans une table `inet`, `icmp` ne vise que l'IPv4. Le ping IPv6 passe par ICMPv6 : `icmpv6 type echo-request`.

### Ce que le noyau garde, et pour combien de temps

`nft add ...` écrit dans le noyau, en mémoire. Un redémarrage efface tout. Pour garder les règles, on les écrit dans `/etc/nftables.conf` (lab 03).

## nftables et iptables

| | iptables | nftables |
|---|---|---|
| Commandes | `iptables`, `ip6tables`, `arptables`, `ebtables` | `nft` seul |
| Tables et chains | Imposées (`filter`, `nat`, `INPUT`...) | Tu les crées et tu les nommes |
| IPv4 + IPv6 | Deux jeux de règles | Une table `inet` |
| Mise à jour | Règle par règle | Atomique avec `nft -f` (tout ou rien) |
| Listes d'IP | Module `ipset` à part | `set` intégré |

Sur un Linux récent, la commande `iptables` est souvent `iptables-nft` : elle écrit des règles nftables en traduisant l'ancienne syntaxe. C'est ce que fait Docker (voir [troubleshooting](troubleshooting.md)).

## Démarrage rapide

```bash
nft list ruleset                       # tout voir
nft add table inet lab                 # une table
nft add chain inet lab input '{ type filter hook input priority 0 ; policy accept ; }'
nft add rule inet lab input tcp dport 22 accept
```

## Labs

| # | Lab | Ce que j'apprends |
|---|---|---|
| 01 | [Les briques](labs/01-les-briques.md) | table, chain, hook, rule, policy, `counter`, `drop` / `reject`, handle |
| 02 | Pare-feu serveur *(à venir)* | `policy drop`, `ct state` (suivi de connexions), loopback, ne pas se couper |
| 03 | Sets et fichier *(à venir)* | `set`, `nft -f`, `/etc/nftables.conf`, rechargement atomique |
| 04 | NAT, Docker, Kubernetes *(à venir)* | `masquerade`, `dnat`, `iptables-nft`, lire les tables de Docker et kube-proxy |

Commandes : [cheatsheet](cheatsheet.md). Erreurs à éviter : [troubleshooting](troubleshooting.md).

## Ressources

- Doc officielle : https://wiki.nftables.org
- `man nft`
