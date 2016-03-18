Welcome to the test-cassandra-repository wiki!

Example code got from [Spring documentation](http://docs.spring.io/spring-data/cassandra/docs/1.0.5.RELEASE/reference/html/cassandra.core.html).

Maven and Gradle plugins are available on [Spring Data Cassandra](http://projects.spring.io/spring-data-cassandra/) page. 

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

Build example:
```
JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::") mvn package
```
Execute:
```
mvn exec:java -Dexec.mainClass="org.example.app.Main"
```

Works good with [IntelliJ Idea](https://www.jetbrains.com/idea/) Community Edition 15 and [Java SDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).