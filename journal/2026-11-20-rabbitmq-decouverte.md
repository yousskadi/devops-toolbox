# 2026-11-20 : RabbitMQ, découverte (lab 01)

Vault est en pause au lab 04 pour préparer un entretien : RabbitMQ, puis Kafka, puis retour à Vault.

## Ce que j'ai appris

- Un **message broker** découple deux applications : le producer dépose son message et repart. Si le consumer est en panne, les messages attendent dans la queue.
- Sans broker, un appel HTTP vers un service en panne échoue : le message est perdu, sauf retry codé à la main.
- Les messages survivent à un redémarrage de RabbitMQ seulement avec une queue **durable** et des messages **persistent**.
- Le producer publie toujours vers un **exchange**, jamais directement dans une queue. Chaque queue est liée au **default exchange** avec une routing key égale à son nom.
- Un message dont la routing key ne correspond à aucun binding est **unroutable** et jeté sans prévenir. Parades : `mandatory`, alternate exchange.
- RabbitMQ crée 7 exchanges au démarrage (`amq.*` et le default).
- Compteurs d'une queue : **Ready** (en attente), **Unacked** (livré, pas encore acquitté), **Total**.
- **Nack** = le consumer répond explicitement « échec ». Avec `requeue=true`, le message revient en Ready et `redelivered` passe à `true`.
- **Poison message** : un message remis en queue à l'infini. Parade : `requeue=false` et une DLQ.
- Types d'exchange : direct (clé exacte), fanout (copie partout), topic (`*` = un mot, `#` = zéro ou plusieurs), headers (rare).

## Erreurs rencontrées

- J'ai cru que le message restait en queue parce que Unacked valait 0. En réalité, l'interface avait envoyé un nack avec requeue.
- J'ai répondu « 1 partout » pour Ready, Unacked et Total. Unacked valait 0, puisque personne ne lisait la queue.
- Je n'ai pas trouvé « Redelivered » dans l'interface web : c'est un symbole dans le message lu, pas un menu.

## Prochaine étape

Finir le lab 01 (`redelivered` via l'API), puis fanout, topic, DLQ et questions d'entretien. Ensuite Kafka.
