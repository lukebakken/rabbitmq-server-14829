## Run RabbitMQ

### `advanced.config`

```
docker run --rm --name rabbitmq --publish 5672:5672 --publish 15672:15672 --mount "type=bind,source=$PWD/advanced.config,target=/etc/rabbitmq/advanced.config,readonly" rabbitmq:management
docker exec rabbitmq rabbitmqctl environment > advanced.config-env.txt
```

### `rabbitmq.conf`

```
docker run --rm --name rabbitmq --publish 5672:5672 --publish 15672:15672 --mount "type=bind,source=$PWD/rabbitmq.conf,target=/etc/rabbitmq/rabbitmq.conf,readonly" rabbitmq:management
docker exec rabbitmq rabbitmqctl environment > rabbitmq.conf-env.txt
```

Then, compare the `log` sections between the two.
