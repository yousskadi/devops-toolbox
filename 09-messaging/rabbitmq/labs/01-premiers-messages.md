# Lab 01 : premiers messages

**Objectif :** lancer RabbitMQ, créer une queue, publier un message, le lire, et voir la différence entre ack et nack.

Testé avec RabbitMQ 4.1.8 (`rabbitmq:4.1-management`).

## 1. Pourquoi un message broker

```
Sans broker :  [Site e-commerce] ──HTTP──> [Service email]   (email en panne = commande en échec ou email perdu)
Avec broker :  [Site e-commerce] ──> [ RabbitMQ ] ──> [Service email]
```

Si le service email est arrêté 10 minutes, les messages s'accumulent dans la queue. Au redémarrage, le consumer les lit à son rythme (réglé par le prefetch).

⚠️ Les messages survivent à un redémarrage de RabbitMQ seulement si la queue est **durable** et le message **persistent**.

## 2. Lancer RabbitMQ

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4.1-management
docker exec rabbitmq rabbitmq-diagnostics -q ping
```

- `5672` : le port AMQP, utilisé par les applications.
- `15672` : l'interface web et l'API HTTP (plugin management), login `guest` / `guest`.

Au démarrage, RabbitMQ crée déjà 7 exchanges :

```bash
docker exec rabbitmq rabbitmqctl list_exchanges -q name type
```

| Exchange | Type | Rôle |
|---|---|---|
| `(AMQP default)` | direct | le default exchange, sans nom |
| `amq.direct` | direct | routing key exacte |
| `amq.topic` | topic | routing key avec jokers |
| `amq.fanout` | fanout | copie dans toutes les queues liées |
| `amq.headers`, `amq.match` | headers | routage selon les en-têtes |
| `amq.rabbitmq.trace` | topic | interne, traçage |

## 3. Créer une queue

Interface web : **Queues and Streams** → **Add a new queue** → Type `Classic`, Name `emails`, Durability `Durable`.

Dans la section **Bindings** de la queue, un binding existe déjà : le default exchange, avec la routing key `emails`.

## 4. Publier et lire

Interface web : **Exchanges** → **(AMQP default)** → **Publish message**, routing key `emails`.

Ou avec l'API HTTP :

```bash
A="-s -u guest:guest -H content-type:application/json"
curl $A -X POST localhost:15672/api/exchanges/%2F/amq.default/publish \
  -d '{"routing_key":"emails","payload":"test","payload_encoding":"string","properties":{}}'
# {"routed":true}  →  false si aucune queue ne correspond
```

Lire les compteurs :

```bash
docker exec rabbitmq rabbitmqctl list_queues -q name messages_ready messages_unacknowledged messages
```

- **Ready** : en attente.
- **Unacked** : livré à un consumer, pas encore acquitté.
- **Total** : Ready + Unacked.

```
publish ──> [Ready] ──livré──> [Unacked] ──ack──> supprimé
               ^                   │
               └── nack requeue ou consumer planté
```

Lire un message sans le supprimer (le mode s'appelle « Nack message requeue true » dans l'interface) :

```bash
curl $A -X POST localhost:15672/api/queues/%2F/emails/get \
  -d '{"count":1,"ackmode":"ack_requeue_true","encoding":"auto"}'; echo
```

Au second appel, `redelivered` passe à `true`. Dans l'interface web, c'est la ligne **Redelivered** du message lu (`●` déjà livré, `○` première livraison).

Avec l'Ack Mode `Automatic ack`, le message est supprimé : Ready et Total retombent à 0.

| Réponse du consumer | Effet |
|---|---|
| `ack` | traité, message supprimé |
| `nack` + `requeue=true` | échec, retour en Ready |
| `nack` + `requeue=false` | échec définitif : jeté, ou envoyé en DLQ si elle existe |
| connexion coupée sans réponse | retour en Ready |

## 5. Les types d'exchange

```
DIRECT   routing key exacte           "email" ──> [emails]
FANOUT   ignore la routing key         msg ──> toutes les queues liées
TOPIC    mots séparés par des points   "commande.fr.payee" ──> binding "commande.fr.*" ✔, "commande.#" ✔
```

- `*` remplace exactement un mot. `#` en remplace zéro, un ou plusieurs.
- `commande.payee` ne passe pas `commande.*.payee`, mais passe `commande.#`.
- `commande` seul passe aussi `commande.#`.

## Pièges retenus

- **Message unroutable** : aucune queue ne correspond à la routing key, RabbitMQ le jette sans prévenir. Parades : flag `mandatory` ou **alternate exchange**.
- **Poison message** : un message qui fait planter le consumer, remis en queue à l'infini par un nack. Parade : `requeue=false` et une DLQ.
- **Unacked qui grimpe sans redescendre** : un consumer bloqué, à surveiller.

## À faire à la prochaine séance

- ~~Publier et lire deux fois avec `ack_requeue_true` pour voir `redelivered` passer à `true`.~~ Fait le 2026-12-04.
- ~~Pratiquer un exchange fanout~~ (fait le 2026-12-04, voir le journal) et un exchange topic.
- Mettre en place une DLQ.
- Questions d'entretien, puis Kafka.
