# 2026-12-18 : nftables, lab 01 (les briques)

## Ce que j'ai appris

- Trois niveaux emboîtés : la table range des chains, la chain range des rules. Seule une chain de base (avec `type`, `hook`, `priority`) voit des paquets.
- Le ruleset d'un conteneur Docker n'est pas vide : `table ip nat` redirige le DNS interne `127.0.0.11`. Une chain sans hook (`DOCKER_OUTPUT`) reçoit les paquets par un `jump`.
- Le hook choisit quels paquets la chain voit : une requête entrante passe par `prerouting` puis `input`, la réponse par `output` puis `postrouting`.
- `nft` réécrit `priority 0` en `priority filter`. Autres noms : `dstnat` (-100), `srcnat` (100).
- ICMP n'a pas de port : on filtre le ping par son type, `icmp type echo-request`. Dans une table `inet`, le ping IPv6 demande `icmpv6`.
- Avec `drop`, un seul curl donne 3 paquets : 3 SYN retransmis (t = 0, 1, 3 s), pas un handshake. Avec `reject with tcp reset`, 1 SYN et échec immédiat (curl code 7).
- Une connexion HTTP complète compte 7 paquets entrants (SYN, ACK, GET, ACK, ACK, FIN, ACK).
- Le handle est un identifiant, pas une position : la rule insérée en haut avait le handle 5, au-dessus du 4.
- Un `counter` seul en haut de chain compte tout, y compris ce qui finit dans la policy, puis laisse passer à la rule suivante.

## Erreurs rencontrées

- J'ai pensé qu'une chain était une rule. Une chain est le contenant (le videur), une rule est une ligne de sa liste.
- J'ai expliqué les 3 paquets du `drop` par le handshake. Ce sont 3 SYN retransmis : le serveur ne répond jamais.
- J'ai testé `getent hosts client` dans le client au lieu du serveur. Dans le serveur, avec `policy drop`, la résolution reste bloquée (`timeout 15` renvoie 124) : la réponse DNS revient par `input` et la policy la jette.

## État laissé

Les conteneurs `nft-server` et `nft-client` tournent encore, sur le réseau `nft-lab`. La table `inet lab` est supprimée. Pour tout arrêter : `docker stop nft-server nft-client && docker network rm nft-lab`.

## Prochaine étape

Lab 02 : pare-feu serveur en `policy drop`, `ct state established,related`, loopback, ne pas se couper de SSH.
