Example needs [Cassandra 2](http://cassandra.apache.org/) to be available on localhost port 9042.
This can be done via official [Cassandra Docker](https://hub.docker.com/_/cassandra/):
```bash
sudo docker run --rm --name cassandra -p 9042:9042 cassandra:2
```
Enter `cqlsh`
```bash
sudo docker exec -it cassandra cqlsh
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