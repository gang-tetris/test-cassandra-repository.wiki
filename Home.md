Welcome to the test-cassandra-repository wiki!

Example code got from [Spring documentation](http://docs.spring.io/spring-data/cassandra/docs/1.0.5.RELEASE/reference/html/cassandra.core.html).

Maven and Gradle plugins are available on [Spring Data Cassandra](http://projects.spring.io/spring-data-cassandra/) page.

Example needs [Cassandra 2](http://cassandra.apache.org/) to be available on localhost port 9042.
This can be done via official [Cassandra Docker](https://hub.docker.com/_/cassandra/):
```bash
sudo docker run --rm -p 9042:9042 cassandra:2
```

Works good with [IntelliJ Idea](https://www.jetbrains.com/idea/) Community Edition 15 and [Java SDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).