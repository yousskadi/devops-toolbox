# Contexte pour Claude : devops-toolbox

Ce fichier garde la mémoire de notre travail, d'une session à l'autre. Claude Code le lit automatiquement quand il est lancé depuis `~/TP`.

## Qui / quoi

- Youssef apprend les outils DevOps en pratique. On échange **en français**.
- Repo : https://github.com/yousskadi/devops-toolbox (public). Racine locale : `~/TP`.
- Structure : un dossier par domaine (`01-linux` … `08-cloud`). Chaque outil a `README.md`, `cheatsheet.md`, `troubleshooting.md` et `labs/` (modèle dans `_template/`). Notes de séance dans `journal/`.

## Environnement

- WSL2, Docker, cluster **kind** nommé `vault` (conteneur `vault-control-plane`).
- **Vault 1.19 en mode dev** : conteneur `vault`, port 8200, token `root`, compose dans `04-security-secrets/vault/docker-compose.yml` (`name: vault`, réseau `vault_default`).
  - Stockage **en mémoire** : tout est perdu au redémarrage → `bash labs/bootstrap-eso-demo.sh` recrée `kv/org/dev` et `kv/org/prod` pour le tuto ESO.
  - Commandes Vault : `cd ~/TP/04-security-secrets/vault && source labs/env.sh`, puis `vault ...` (le CLI tourne dans le conteneur, `VAULT_TOKEN=<t> vault ...` pour changer d'identité).
- ESO 2.14.0 dans le namespace `external-secrets`. Namespace de démo : `demo`.
- **Démarrer / arrêter toute la stack** : `bash 04-security-secrets/stack/stack-up.sh` (idempotent, recrée ce qui manque) et `stack-down.sh` (stop ; `--delete` pour tout supprimer). Testé le 2026-10-31 : relance ~1 min 30, depuis zéro ~6 min.
- **RabbitMQ 4.1** : conteneur `rabbitmq` (`rabbitmq:4.1-management`), ports 5672 (AMQP) et 15672 (interface web, `guest` / `guest`). Sans volume : supprimer le conteneur efface tout.
- Contrôle navigateur d'Archify : pas de Chrome installé dans WSL et le Chromium complet de Playwright échoue, mais le headless shell fonctionne : `ARCHIFY_CHROME=$(ls ~/.cache/ms-playwright/chromium_headless_shell-*/*/chrome-headless-shell)`.
- Diagrammes Archify dans `04-security-secrets/vault/diagrams/`. GitHub Pages volontairement non activé.

## Avancement

| Parcours | Où on en est |
|---|---|
| Vault (`04-security-secrets/vault/labs/`) | Labs **01 à 03 et bonus OIDC/Keycloak terminés** (2026-11-02). **En pause** depuis le 2026-11-20 (préparation d'entretien). Reprise : lab 04 (secrets dynamiques, base de données). |
| RabbitMQ (`09-messaging/rabbitmq/labs/`) | Lab 01 terminé, fanout et fiabilité vus (2026-12-04 : persistent, ack, publisher confirms, idempotence). **En pause** depuis le 2026-12-16. Reprise : topic, DLQ, questions d'entretien, puis Kafka. |
| nftables (`01-linux/nftables/labs/`) | Démarré le 2026-12-16, **priorité** (préparation d'entretien). **Lab 01 terminé** (2026-12-18). Reprise : lab 02 (pare-feu serveur, `ct state`). Plan : 02 pare-feu serveur, 03 sets et fichier, 04 NAT, Docker, k8s. |

Les détails de chaque séance sont dans `journal/`.

## Façon de travailler (préférences de Youssef)

- **Guider pas à pas** : une étape à la fois, peu de commandes d'un coup et chacune expliquée, puis Youssef les lance et colle la sortie.
- **Expliquer avant de faire** (décidé le 2026-12-16) : pour chaque notion, ce que c'est, à quoi ça sert, comment ça marche, le piège. Puis la commande, puis on lit la sortie ensemble, puis une question de vérification. Pas de prédiction sur une notion pas encore expliquée.
- Chaque outil garde une **doc réutilisable** : concepts dans `README.md`, commandes et TIPS dans `cheatsheet.md`, erreurs à éviter dans `troubleshooting.md`.
- Explications **claires et simples** : une phrase, une analogie, un exemple concret, **l'utilité en prod**.
- Corriger les réponses avec bienveillance : ✅ juste, 🟡 à nuancer, ❌ faux, avec la bonne explication.
- Après chaque séance : mettre à jour `journal/`, le `troubleshooting.md` de l'outil et l'avancement, puis commit et push **seulement après accord**.

## Règles

- **Ne jamais écrire dans le Vault de Youssef sans lui demander.** Pour vérifier un comportement, utiliser un conteneur jetable : `docker run -d --rm --name vault-scratch -e VAULT_DEV_ROOT_TOKEN_ID=root hashicorp/vault:1.19.0`.
- Ne pas relancer `docker compose up` sur le Vault dev sans prévenir (une recréation du conteneur efface tout).
- Tester chaque commande avant de la mettre dans un tuto.
- Ne rien publier qui ressemble à un secret réel. Le `.gitignore` exclut `init.txt`, `*.snap`, `*.key`, `*.crt`, `*.pem`.
