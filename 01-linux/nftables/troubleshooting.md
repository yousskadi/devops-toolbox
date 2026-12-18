# nftables : troubleshooting

Format : **symptôme** → cause → solution. J'ajoute une entrée à chaque erreur rencontrée.

## Les erreurs à éviter

- **`nft flush ruleset` sur une machine partagée** : efface aussi les tables de Docker, kube-proxy ou firewalld. Supprimer seulement sa table : `nft delete table inet lab`.
- **Passer la policy à `drop` sans autoriser SSH avant** : tu te coupes de ta session à distance. Voir lab 02.
- **Modifier une table marquée `managed by iptables-nft`** : l'outil qui l'a créée la réécrit et tes changements disparaissent.
- **Oublier que tout est en mémoire** : un redémarrage efface les règles tapées avec `nft add`. Voir lab 03.

## `Warning: table ip nat is managed by iptables-nft, do not touch!`

- **Cause :** un outil (ici Docker, pour son DNS interne `127.0.0.11`) a écrit cette table avec `iptables-nft`.
- **Solution :** rien à faire. Ne pas la modifier. Créer sa propre table à côté.
- **Vu le :** 2026-12-16 (lab 01)

## `XT target DNAT not found` dans `nft list ruleset`

- **Cause :** la table a été écrite avec la syntaxe iptables (« XT » = extensions de x_tables). `nft` sait l'afficher en partie seulement.
- **Solution :** message sans gravité. Pour lire ces règles en entier : `iptables-nft -t nat -S`.
- **Vu le :** 2026-12-16 (lab 01)

## `Error: No such file or directory; did you mean chain 'input' in table inet 'lab'?`

- **Cause :** faute de frappe dans le nom de la chain ou de la table (`inptu`).
- **Solution :** relire le nom. `nft` propose la bonne orthographe.
- **Vu le :** 2026-12-16 (lab 01)

## `Error: No such file or directory; did you mean table 'lab' in family inet?`

- **Cause :** famille oubliée. Sans famille, `nft` suppose `ip`, et la table `ip lab` n'existe pas.
- **Solution :** écrire la famille : `nft add rule inet lab input ...`.
- **Vu le :** 2026-12-16 (lab 01)

## `Error: syntax error, unexpected tcp, expecting handle`

- **Cause :** suppression d'une rule par son texte (`nft delete rule inet lab input tcp dport 8080 drop`). nftables ne l'accepte pas.
- **Solution :** `nft -a list chain inet lab input`, lire le `# handle N`, puis `nft delete rule inet lab input handle N`.
- **Vu le :** 2026-12-16 (lab 01)

## `Error: syntax error, unexpected string` sur `nft reset rules`

- **Cause :** `reset rules` (remettre les compteurs à 0) n'existe qu'à partir de nftables 1.0.8. Debian 12 a la 1.0.6. Et `nft reset counters` ne remet à 0 que les compteurs nommés, pas les `counter` dans les rules.
- **Solution :** en 1.0.6, `nft flush chain` puis réécrire les rules.
- **Vu le :** 2026-12-16 (lab 01)

## Le client attend 3 s puis `curl` renvoie le code 28

- **Cause :** une rule `drop` (ou une policy `drop`) jette les paquets sans répondre. Le client attend jusqu'au timeout.
- **Solution :** chercher la rule dont le `counter` augmente. Pour une erreur immédiate, utiliser `reject`.
- **Vu le :** 2026-12-16 (lab 01)

## Après `policy drop`, le serveur ne résout plus les noms

- **Symptôme :** `getent hosts client` lancé **dans le serveur** reste bloqué (`timeout 15 getent ...` renvoie le code 124). Le curl vers le port autorisé marche toujours.
- **Cause :** la question DNS sort par `output`, mais la réponse revient par `input` depuis le port source 53. Aucune rule ne l'accepte, donc la policy `drop` la jette. Même effet sur `apt-get update` et les appels d'API sortants.
- **Solution :** autoriser les réponses avec `ct state established,related accept` en haut de la chain (lab 02).
- **Piège de test :** lancer `getent` dans le client, qui n'a pas de pare-feu, ne prouve rien.
- **Vu le :** 2026-12-18 (lab 01, exercice 2)

## Après `nft flush ruleset`, le conteneur ne résout plus les noms

- **Cause :** la commande a effacé `table ip nat` de Docker, qui redirige le DNS interne `127.0.0.11`. `getent hosts client` renvoie le code 2.
- **Solution :** redémarrer le conteneur (Docker recrée la table). À l'avenir, supprimer seulement sa table.
- **Vu le :** 2026-12-16 (lab 01, test de préparation)
