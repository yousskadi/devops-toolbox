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
