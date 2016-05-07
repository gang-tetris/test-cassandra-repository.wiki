Example needs [Cassandra 2](http://cassandra.apache.org/) to be available on localhost port 9042.
This can be done via [Cassandra Wrapper Docker](https://hub.docker.com/r/gangtetris/cassandra/):
```bash
docker run --rm -e "MAX_HEAP_SIZE=1G" -e "HEAP_NEWSIZE=200M" \
                gangtetris/cassandra:2.2
```
Enter `cqlsh`
```bash
docker exec -it cassandra cqlsh
```
create keyspace and table
```sql
CREATE KEYSPACE mykeyspace WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 3};
CREATE TABLE mykeyspace.person(id varchar PRIMARY KEY , name varchar, age int);
```

Also `migrations.cql` file is available in root folder of the project. To execute it run
```bash
cqlsh -f migrations.cql
```