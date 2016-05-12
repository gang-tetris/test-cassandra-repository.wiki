Example needs [Cassandra 2](http://cassandra.apache.org/) to be available on localhost port 9042.
This can be done via [Cassandra Wrapper Docker](https://hub.docker.com/r/gangtetris/cassandra/):
```bash
docker run --rm -e "MAX_HEAP_SIZE=1G" -e "HEAP_NEWSIZE=200M" \
                --name cassandra gangtetris/cassandra:2.2
```
To run migrations just execute script from the root directory of the project
```bash
run_migrations.sh
```
Enter `cqlsh`
```bash
docker exec -it cassandra cqlsh
```