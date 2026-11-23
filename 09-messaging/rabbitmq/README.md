# RabbitMQ

> Un message broker : il reçoit les messages d'une application, les garde dans des queues et les remet à une autre application quand elle est prête.

## Quand l'utiliser (et quand ne pas l'utiliser)

- ✅ Distribuer des tâches à des workers (envoi d'emails, génération de PDF).
- ✅ Découpler des services : le producer dépose son message et repart, même si le consumer est en panne.
- ✅ Lisser un pic de charge : le consumer traite les messages à son rythme.
- ❌ Garder un historique d'événements à relire plus tard : un message acquitté est supprimé. Kafka convient mieux à ce besoin.

## Concepts clés

| Concept | En une phrase |
|---|---|
| Producer | L'application qui publie un message. |
| Exchange | L'aiguilleur : il reçoit le message et choisit la ou les queues. Il ne stocke rien. |
| Binding | La règle qui relie un exchange à une queue. |
| Routing key | L'étiquette collée sur le message, que l'exchange compare aux bindings. |
| Queue | La file qui stocke les messages jusqu'à leur lecture. |
| Consumer | L'application qui lit les messages. |
| Default exchange | L'exchange sans nom. Chaque queue y est liée avec une routing key égale à son nom. |
| Ack / nack | La réponse du consumer : « traité, supprime » ou « échec ». |
| Prefetch | Le nombre maximal de messages livrés à un consumer et pas encore acquittés. |
| Vhost | Un espace isolé dans RabbitMQ, avec ses propres queues et droits (`/` par défaut). |

```mermaid
flowchart LR
  P[Producer] -->|routing key| E{Exchange}
  E -->|binding| Q1[(Queue emails)]
  E -->|binding| Q2[(Queue sms)]
  Q1 --> C1[Consumer email]
  Q2 --> C2[Consumer sms]
```

## Démarrage rapide

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4.1-management
docker exec rabbitmq rabbitmq-diagnostics -q ping
# Interface web : http://localhost:15672 (guest / guest)
```

Sans volume, tout est perdu si le conteneur est supprimé.

## Labs

| # | Lab | Ce que j'apprends |
|---|---|---|
| 01 | [Premiers messages](labs/01-premiers-messages.md) | Lancer RabbitMQ, créer une queue, publier, lire, ack et nack |

## Ressources

- Doc officielle : https://www.rabbitmq.com/docs
- Tutoriels officiels : https://www.rabbitmq.com/tutorials
