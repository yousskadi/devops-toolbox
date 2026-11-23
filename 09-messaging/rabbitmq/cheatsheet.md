# RabbitMQ : cheatsheet

## Les indispensables

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4.1-management
docker exec rabbitmq rabbitmq-diagnostics -q ping
docker exec rabbitmq rabbitmqctl list_queues -q name messages_ready messages_unacknowledged messages
docker exec rabbitmq rabbitmqctl list_exchanges -q name type
```

Interface web : http://localhost:15672 (`guest` / `guest`).

## Par thème

### API HTTP (plugin management)

`A="-s -u guest:guest -H content-type:application/json"`, et `%2F` désigne le vhost `/`.

| Commande | Effet |
|---|---|
| `curl $A -X PUT localhost:15672/api/queues/%2F/emails -d '{"durable":true}'` | Crée la queue durable `emails` |
| `curl $A -X POST localhost:15672/api/exchanges/%2F/amq.default/publish -d '{"routing_key":"emails","payload":"test","payload_encoding":"string","properties":{}}'` | Publie via le default exchange, répond `{"routed":true}` ou `false` |
| `curl $A -X POST localhost:15672/api/queues/%2F/emails/get -d '{"count":1,"ackmode":"ack_requeue_true","encoding":"auto"}'` | Lit un message et le remet en queue |
| même commande avec `"ackmode":"ack_requeue_false"` | Lit un message et le supprime |

### Jokers des bindings topic

| Motif | `commande.payee` | `commande.fr.payee` | `commande` |
|---|---|---|---|
| `commande.*` | ✔ | ✖ | ✖ |
| `commande.*.payee` | ✖ | ✔ | ✖ |
| `commande.#` | ✔ | ✔ | ✔ |
