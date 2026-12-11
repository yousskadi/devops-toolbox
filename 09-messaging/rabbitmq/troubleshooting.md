# RabbitMQ : troubleshooting

Format : **symptôme** → cause → solution. J'ajoute une entrée à chaque erreur rencontrée.

## Je ne trouve pas « Redelivered » dans l'interface web

- **Cause :** l'information n'est pas dans un menu. Elle apparaît seulement dans le cadre du message lu par **Get messages**, sous forme de symbole (`●` déjà livré, `○` première livraison).
- **Solution :** passer par l'API HTTP, qui affiche `"redelivered":true` ou `false` en clair (voir [lab 01](labs/01-premiers-messages.md), section 4).
- **Vu le :** 2026-11-20 (lab 01)

## Un message publié n'arrive dans aucune queue

- **Cause :** sa routing key ne correspond à aucun binding. Le message est unroutable et RabbitMQ le jette sans erreur.
- **Solution :** vérifier la réponse `{"routed":false}` de l'API, les bindings de l'exchange, puis utiliser le flag `mandatory` ou un alternate exchange.
- **Vu le :** 2026-11-20 (lab 01, en théorie)

## Les messages ont disparu après un redémarrage, alors que la queue est durable

- **Cause :** les messages étaient **transient**. L'API publie en transient si `properties` ne contient pas `delivery_mode`. Une queue durable garde sa définition, pas ses messages transient.
- **Solution :** publier avec `"properties":{"delivery_mode":2}` (persistent). Il faut les deux : queue durable et message persistent.
- **Vu le :** 2026-12-04 (fanout, `docker restart rabbitmq`)

## L'API répond `204` à la création d'un exchange, pas `201`

- **Cause :** les deux codes signifient un succès (famille 2xx). `204` veut dire « fait, sans corps de réponse ».
- **Solution :** rien à corriger. Vérifier l'exchange avec `docker exec rabbitmq rabbitmqctl list_exchanges -q name type durable`.
- **Vu le :** 2026-12-04 (création de `notifications`)
