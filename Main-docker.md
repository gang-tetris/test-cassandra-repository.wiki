To build the docker just run
```bash
docker build -t test-cassandra-repository .
```

To run the docker you should
- start Cassandra Docker and run needed migrations first as explained in [Cassandra wiki page](https://github.com/gang-tetris/test-cassandra-repository/wiki/Cassandra),
- start RabbitMQ Docker as explained in [RabbitMQ wiki page](https://github.com/gang-tetris/test-cassandra-repository/wiki/RabbitMQ).

Then run
```bash
docker run --rm \
           --link cassandra:cassandra \
           --link rabbit:rabbit \
           test-cassandra-repository
```