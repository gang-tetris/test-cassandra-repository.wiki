Example needs [RabbitMQ 3](https://www.rabbitmq.com/) to be available on localhost port 5672.
This can be done via official [RabbitMQ Docker](https://hub.docker.com/_/rabbitmq/):
```bash
sudo docker run --rm --name rabbit -p 5672:5672 rabbitmq:3
```