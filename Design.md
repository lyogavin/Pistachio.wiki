## Architecture

Key value data writing to Pistachio are sharded into n partitions according to configurable partitioner function. Each partition can have m replicas. Where only one of them is elected as master through Zookeeper. Pistachio client library caches the master/slave node status from Zookeeper, can send all reads and writes requests to master. Master writes the data to local in-memory cache, then sends the data to Kafka then acknowledge to client. All the replicas (including master) will then consume the data from Kafka and persist the changes to its local storage engine (can be in-mem engine, Kyoto Cabinet or Rocks DB). Data in master's memory cache can serve read before data are consumed from Kafka. After the change is fetched from Kafka, it can be removed.

There's a Pistachio Supervisor process (embedded in each Pistachio server) monitors and manages the Pistachio cluster. It ensures the Kafka and Pistachio servers are co-located, when any partition is under replicated or not balanced, it'll coordinate the auto re-replication and re-balance with RUSH algorithm. 

![architecture](http://lyogavin.github.io/Pistachio/images/architecture.png)

## Use Kafka as WAL(write ahead log)

Kafka is used as a WAL. We normally enable replication in Kafka to make sure fault tolerance and consistency of data. Data are considered secured once it's persisted in Kafka. One topic is created for each partition in pistachio. Kafka allocates unique incremental sequence id for each message in the queue which can be used to de-dup and replay for failure data recovery. As shown in below diagram, offset is stored in each key value and periodically the offset of the partition is persisted into the local storage.

![local storage structure](http://lyogavin.github.io/Pistachio/images/localstorage.png)

When the server is recovered from a failure, or restarted, it firstly fetch the last offset, then replay the messages from that offset. Their can be a duplicated messages as we don't persist the partition offset for every writes. So the offset in each key value can be used to dedup. With this kind of client side offset persistence "exact once" messaging semantics can be achieved.

Because Pistachio can achieve very good throughput, network bandwidth can easily become the bottleneck. In network bound use cases (like distributed word2vec) Kafka and Pistachio can be deployed in the same set of servers. Pistachio supervisor will monitor the state of the cluster and try the best to co-locate partitions in Pistachio and Kafka to minimize the network communication between Kafka and Pistachio.

## Leader re-election in master failures

When a server is down, the failure will be detected by Zookeeper. The slave server of this partition will notice this and try to become master. Before the slave can serve this partition as master, it needs to firstly make sure it catches up to the latest offset in Kafka for this topic. This way we can make sure consistency.  

## Local in-memory cache for read after write consistency

Without the local in mem cache the system can achieve eventual consistency but not in the scenario where the client needs to read the data right after writes the data. In order to support read after write consistency, 1, we ensure all the reads and writes go to master, 2, in mem cache is introduced in master node.

Introducing another copy of the data always comes with the challenges to ensure it's consistent with the other copy. The way we ensure this is we guarantee when the data is already in the local storage, we remove the copy from the in-memory cache. There can be tricky race conditions. The updates to the same key may happen when we update the in-memory cache and local storage at the same time. So each update will be assigned a unique sequence id before sending to Kafka. Then when when this updates are fetched from Kafka, the sequence id will be validated in the local in-memory cache. Cache value will be deleted only when the sequence id is the same.

## Use Helix for partition management

Helix is employed to manage the partition, do the leader election for each partition. 

## Network protocol/Threading model

Netty is employed to implement event driven high performance high concurrency network communication layer. Pistachio client automatically makes sure there's only one connection to each server. The protocol is a multiplexing concurrent protocol. Different from normal HTTP or Thrift RPC model, which are request-response model, the next reqeust can't be sent until the previous response is received. In our protocol the client can reuse the same connection to send a bunch of requests and receive the responses asynchronously.

![protocol](http://lyogavin.github.io/Pistachio/images/protocol.png)