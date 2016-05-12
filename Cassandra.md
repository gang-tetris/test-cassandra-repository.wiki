# Start

Example needs [Cassandra 2](http://cassandra.apache.org/) to be available on localhost port 9042.
This can be done via [Cassandra Wrapper Docker](https://hub.docker.com/r/gangtetris/cassandra/):
```bash
docker run --rm -e "MAX_HEAP_SIZE=1G" -e "HEAP_NEWSIZE=200M" \
                --name cassandra gangtetris/cassandra:2.2
```
To enter `cqlsh` just use
```bash
docker exec -it cassandra cqlsh
```

# Migrate

To run migrations just execute script from the root directory of the project
```bash
run_migrations.sh
```

# Clusterize

To add new node to your Cassandra cluster (with max heap size 256MB and heap newsize 100MB), simply run
```bash
MAIN_CASSANDRA_NODE_IP=$(docker inspect --format='{{ .NetworkSettings.IPAddress }}' cassandra)
dockerun --rm -e "MAX_HEAP_SIZE=256M" -e "HEAP_NEWSIZE=100M" \
              -e CASSANDRA_SEEDS="${MAIN_CASSANDRA_NODE_IP}" \
              gangtetris/cassandra:2.2
```