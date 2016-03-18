To build the docker just run
```bash
sudo docker build -it test-cassandra-repository .
```

To run the docker you should start Cassandra Docker and run needed migrations first as explained in [Cassandra wiki page](https://github.com/gang-tetris/test-cassandra-repository/wiki/Cassandra).
Then run
```bash
sudo run --rm --link cassandra:cassandra test-cassandra-repository
```