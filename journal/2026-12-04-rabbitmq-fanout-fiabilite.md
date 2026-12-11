# 2026-12-04 : RabbitMQ, fin du lab 01, fanout et fiabilité

## Ce que j'ai appris

- `redelivered` vaut `false` à la première livraison, puis `true` après un nack avec requeue. Le lab 01 est terminé.
- Dans la réponse de l'API, `"exchange":""` désigne le default exchange. `amq.default` sert seulement d'alias dans l'URL.
- Un exchange **fanout** copie chaque message dans toutes les queues liées et ignore la routing key. Sans binding, le message est unroutable (`{"routed":false}`).
- Une queue garde ses messages tant qu'aucun consumer ne fait d'ack. La durabilité protège contre un autre risque : le redémarrage de RabbitMQ.
- Un message **transient** (`delivery_mode` absent ou 1) vit en RAM seulement. Il disparaît au redémarrage, même dans une queue durable. Un message **persistent** (`delivery_mode: 2`) est écrit sur disque.
- Ne perdre aucun message demande trois protections : publisher confirms (producer), queue durable et message persistent (broker), ack manuel (consumer).
- Ces protections donnent du **at-least-once** : un message peut arriver deux fois. Le consumer doit être **idempotent** : un `message_id` inséré avec contrainte d'unicité, dans la même transaction que le traitement.
- Pour une action externe (email, SMS, API), aucun ordre n'est parfait : on choisit entre doublon possible et perte possible.

## Commandes testées

```bash
A="-s -u guest:guest -H content-type:application/json"
# Exchange fanout et deux queues liées
curl $A -X PUT localhost:15672/api/exchanges/%2F/notifications -d '{"type":"fanout","durable":true}' -w '%{http_code}\n'
for q in notif-email notif-sms; do
  curl $A -X PUT localhost:15672/api/queues/%2F/$q -d '{"durable":true}' -w "$q: %{http_code}\n"
  curl $A -X POST localhost:15672/api/bindings/%2F/e/notifications/q/$q -d '{}' -w "bind $q: %{http_code}\n"
done
# Message persistent
curl $A -X POST localhost:15672/api/exchanges/%2F/notifications/publish \
  -d '{"routing_key":"","payload":"commande 43 validee","payload_encoding":"string","properties":{"delivery_mode":2}}'
```

Résultats : 1 message dans `notif-email` et `notif-sms`, 0 dans `emails`. Après `docker restart rabbitmq`, le message transient a disparu, le persistent est resté.

## Erreurs rencontrées

- J'ai dit que le message restait en queue « parce qu'il est durable ». Il reste parce que personne n'a fait d'ack. Durable et persistent servent au redémarrage du broker.
- Pour éviter un double email, j'ai proposé « vérifier le `message_id` avant d'envoyer ». Deux consumers peuvent vérifier en même temps : il faut réserver l'identifiant par un `INSERT` unique, et choisir l'ordre selon le risque accepté.

## État laissé

L'exchange `notifications` et les queues `notif-email` et `notif-sms` existent. Chacune contient 1 message persistent (`commande 43 validee`).

## Prochaine étape

Topic exchange, puis DLQ, puis questions d'entretien. Ensuite Kafka.
