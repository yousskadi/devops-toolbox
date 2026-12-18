# Lab 01 : les briques (table, chain, rule)

**Objectif :** créer une table, une chain et des rules à la main, puis voir leur effet sur un vrai trafic.

**Prérequis :** Docker qui tourne. Relire la section « Concepts clés » du [README](../README.md).

**Testé le :** 2026-12-16, Debian 12, nftables v1.0.6.

## Le décor

Deux conteneurs jetables sur un réseau Docker dédié :

```mermaid
flowchart LR
  C["nft-client<br/>curl, ping"] -- "HTTP :8080" --> S["nft-server<br/>python http.server<br/>+ nftables"]
```

Le serveur a `--cap-add NET_ADMIN` : le droit de modifier le pare-feu **de son conteneur**. Une erreur reste donc enfermée dedans. Ton WSL, kind et Vault ne sont pas touchés.

## 0. Monter le décor

```bash
docker network create nft-lab
docker run -d --rm --name nft-server --hostname server --network nft-lab --cap-add NET_ADMIN debian:12 sleep infinity
docker run -d --rm --name nft-client --hostname client --network nft-lab debian:12 sleep infinity
```

- `--rm` : Docker supprime le conteneur quand il s'arrête.
- `sleep infinity` : garde le conteneur en vie, on y entre avec `docker exec`.

Installer les outils (environ 30 s) :

```bash
docker exec nft-server bash -c "apt-get update -qq && apt-get install -y -qq nftables python3 iputils-ping"
docker exec nft-client bash -c "apt-get update -qq && apt-get install -y -qq curl iputils-ping"
```

Lancer un petit serveur web sur le port 8080 du serveur :

```bash
docker exec nft-server bash -c "nohup python3 -m http.server 8080 >/dev/null 2>&1 &"
```

Vérifier depuis le client, sans aucune règle :

```bash
docker exec nft-client curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://server:8080
```

**À observer :** `200`. Le serveur répond, rien ne filtre.

Pour la suite, ouvre un shell dans le serveur : `docker exec -it nft-server bash`.

## 1. Lire ce qui existe déjà

**Comprendre.** Le ruleset est l'ensemble des tables chargées dans le noyau. Avant de toucher un pare-feu, on regarde toujours ce qu'il contient : un autre outil a peut-être déjà écrit des règles.

**Faire.**

```bash
nft list ruleset
```

**Observer.** Le conteneur n'est pas vide :

```
# Warning: table ip nat is managed by iptables-nft, do not touch!
table ip nat {
	chain DOCKER_OUTPUT { ... }
	chain OUTPUT {
		type nat hook output priority -100; policy accept;
		...
```

Docker a créé cette table pour son DNS interne (l'adresse `127.0.0.11` qui traduit `server` en IP). Il l'a écrite avec `iptables-nft`, d'où l'avertissement. On n'y touche pas.

**Vérifier.** Pourquoi ne faut-il pas modifier `table ip nat` ici ?

## 2. Créer une table

**Comprendre.** Une table est un rangement. Elle ne filtre rien tant qu'elle n'a pas de chain branchée sur un hook. La famille `inet` couvre IPv4 et IPv6 en une fois.

**Faire.**

```bash
nft add table inet lab
nft list tables
```

**Observer.**

```
table ip nat
table inet lab
```

Le curl du client donne toujours `200` : une table vide ne change rien.

## 3. Créer une chain de base

**Comprendre.** La chain reçoit les paquets du hook où on la branche. Elle a besoin de trois réglages :

- `type filter` : elle sert à filtrer (les autres types : `nat`, `route`).
- `hook input` : elle voit les paquets destinés à cette machine.
- `priority 0` : son rang si d'autres chains sont sur le même hook.

Et d'une `policy` : `accept` pour l'instant, pour ne rien bloquer par erreur.

**Faire.** Les guillemets simples empêchent bash d'interpréter `{`, `}` et `;`.

```bash
nft add chain inet lab input '{ type filter hook input priority 0 ; policy accept ; }'
nft list table inet lab
```

**Observer.**

```
table inet lab {
	chain input {
		type filter hook input priority filter; policy accept;
	}
}
```

`nft` réécrit `priority 0` en `priority filter` : c'est le nom de la valeur 0.

**Vérifier.** Crée une chain sans hook : `nft add chain inet lab perso`. Elle apparaît vide, sans ligne `type ... hook`. Reçoit-elle des paquets ?

## 4. Ajouter une rule qui bloque

**Comprendre.** Une rule se lit de gauche à droite : d'abord les critères, puis les actions.

```
tcp dport 8080   counter   drop
└── critère ──┘  └──── actions ────┘
```

- `tcp dport 8080` : paquets TCP vers le port de destination 8080.
- `counter` : compte les paquets et les octets qui correspondent.
- `drop` : jette le paquet sans répondre.

**Faire.**

```bash
nft add rule inet lab input tcp dport 8080 counter drop
```

Depuis un autre terminal, côté client :

```bash
docker exec nft-client curl -s -o /dev/null -w "%{http_code}\n" --max-time 3 http://server:8080; echo "code retour: $?"
docker exec nft-client ping -c1 -W2 server
```

**Observer.**

- `curl` affiche `000` puis `code retour: 28` après 3 secondes. Le code 28 de curl signifie timeout : personne n'a répondu.
- `ping` passe : la rule ne vise que TCP 8080. ICMP n'est pas concerné, et la policy `accept` le laisse passer.

```bash
nft list chain inet lab input
```

```
tcp dport 8080 counter packets 3 bytes 180 drop
```

Le compteur affiche 3 paquets pour un seul curl. TCP renvoie son paquet d'ouverture (SYN) quand il n'a pas de réponse.

## 5. drop ou reject

**Comprendre.** `drop` fait attendre le client. `reject` lui répond tout de suite « refusé ». Voir le tableau du [README](../README.md#drop-ou-reject).

**Faire.** `flush chain` vide la chain de ses rules, sans supprimer la chain.

```bash
nft flush chain inet lab input
nft add rule inet lab input tcp dport 8080 counter reject with tcp reset
```

Côté client :

```bash
docker exec nft-client curl -s -o /dev/null --max-time 3 http://server:8080; echo "code retour: $?"
```

**Observer.** `code retour: 7`, tout de suite. Le code 7 de curl signifie « connexion refusée ».

**Vérifier.** Sur un serveur exposé à Internet, lequel choisirais-tu, et pourquoi ?

## 6. L'ordre des rules et les handles

**Comprendre.**

- `add` place la rule **en bas** de la chain. `insert` la place **en haut**.
- La lecture s'arrête au premier verdict.
- Chaque rule a un **handle** (un numéro unique). `nft -a` l'affiche. On supprime une rule par son handle, jamais par son texte.

**Faire.**

```bash
nft flush chain inet lab input
nft add rule inet lab input tcp dport 8080 counter drop
nft insert rule inet lab input tcp dport 8080 counter accept
nft -a list chain inet lab input
```

**Observer.**

```
	chain input { # handle 1
		type filter hook input priority filter; policy accept;
		tcp dport 8080 counter packets 0 bytes 0 accept # handle 7
		tcp dport 8080 counter packets 0 bytes 0 drop # handle 6
	}
```

Le `accept` est au-dessus. Le curl du client redonne `200`, et le compteur du `drop` reste à 0 : aucun paquet ne l'atteint.

Supprimer le `accept` avec **son** handle (le tien peut différer de 7) :

```bash
nft delete rule inet lab input handle 7
```

Le curl est de nouveau bloqué.

## 7. Nettoyer

Supprimer seulement **ta** table :

```bash
nft delete table inet lab
nft list tables
```

Il reste `table ip nat`, celle de Docker.

⚠️ N'utilise pas `nft flush ruleset` ici. Il efface aussi la table de Docker, et le conteneur ne résout plus les noms (`getent hosts client` échoue). Détail dans le [troubleshooting](../troubleshooting.md).

Fin du lab, côté WSL :

```bash
docker stop nft-server nft-client
docker network rm nft-lab
```

## Exercices

1. Bloque le ping (protocole `icmp`) vers le serveur, en laissant passer le port 8080.
2. Passe la policy de la chain à `drop` : `nft chain inet lab input '{ policy drop ; }'`. Que deviennent le curl et le ping ? Pourquoi ?
3. Ajoute une rule `counter` seule (sans verdict) en haut de la chain. Que compte-t-elle ?

## Ce que je retiens (séance du 2026-12-18)

- Une table contient des chains, et une chain contient des rules.
- Le hook est le point de passage où la chain est branchée. Il décide quels paquets elle voit : `input` pour ce qui arrive vers la machine.
- `drop` jette sans répondre et le client attend (curl code 28). `reject` répond un refus et le client échoue tout de suite (curl code 7).
- La première rule qui a un verdict gagne. `insert` met en haut, `add` en bas. On supprime une rule par son handle.
- `policy drop` sur `input` bloque aussi les réponses aux demandes de la machine, comme le DNS.
