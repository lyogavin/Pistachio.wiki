## Architecture

Key value data writing to Pistachio are sharded into n partitions according to configurable partitioner function. Each partition can have m replicas. Where only one of them is elected as master through Zookeeper. Pistachio client library caches the master/slave node status from Zookeeper, can send all reads and writes requests to master. Master writes the data to local in-memory cache, then sends the data to Kafka then acknowledge to client. All the replicas (including master) will then consume the data from Kafka and persist the changes to its local storage engine (can be in-mem engine, Kyoto Cabinet or Rocks DB). Data in master's memory cache can serve read before data are consumed from Kafka. After the change is fetched from Kafka, it can be removed.

![architecture](http://lyogavin.github.io/Pistachio/images/architecture.png)

## Use Kafka as WAL(write ahead log)

## Local cache for read after write consistency

## User Helix for partition management