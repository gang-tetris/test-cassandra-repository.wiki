Welcome to the test-cassandra-repository wiki!

Example code got from [Spring documentation](http://docs.spring.io/spring-data/cassandra/docs/1.0.5.RELEASE/reference/html/cassandra.core.html).

Maven and Gradle plugins are available on [Spring Data Cassandra](http://projects.spring.io/spring-data-cassandra/) page. 

Build example:
```
JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::") mvn package
```
Execute:
```
mvn exec:java -Dexec.mainClass="org.example.app.Main" -Dexec.args="cassandra rabbit"
```

Works good with [IntelliJ Idea](https://www.jetbrains.com/idea/) Community Edition 15 and [Java SDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).