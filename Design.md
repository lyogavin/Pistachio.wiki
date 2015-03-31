## Architecture

Key value data writing to Pistachio are sharded into n partitions according to configurable partitioner function. Each partition can have m replicas. Where only one of them is elected as master through Zookeeper. Pistachio client library caches the master/slave node status from Zookeeper, can send all reads and writes requests to master. Master writes the data to local in-memory cache, then sends the data to Kafka then acknowledge to client. All the replicas (including master) will then consume the data from Kafka and persist the changes to its local storage engine (can be in-mem engine, Kyoto Cabinet or Rocks DB). Data in master's memory cache can serve read before data are consumed from Kafka. After the change is fetched from Kafka, it can be removed.

![architecture](http://lyogavin.github.io/Pistachio/images/architecture.png)

## Use Kafka as WAL(write ahead log)

Kafka is used as a WAL. We normally enable replication in Kafka to make sure fault tolerance and consistency of data. Data are considered secured once it's persisted in Kafka. One topic is created for each partition in pistachio. Kafka allocates unique incremental sequence id for each message in the queue which can be used to de-dup and replay for failure data recovery. As shown in below diagram, offset is stored in each key value and periodically the offset of the partition is persisted into the local storage.

![local storage structure](http://lyogavin.github.io/Pistachio/images/localstorage.png)

When the server is recovered from a failure, or restarted, it firstly fetch the last offset, then replay the messages from that offset. Their can be a duplicated messages as we don't persist the partition offset for every writes. So the offset in each key value can be used to dedup. With this kind of client side offset persistence "exact once" messaging semantics can be achieved.

## Leader re-election in master failures

## Local cache for read after write consistency

## User Helix for partition management