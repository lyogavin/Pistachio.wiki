There are mainly 3 configuration files located at "config" directory.

### pistachio.properties
pistachio.properties is the config file for all the main configurations of pitachio. We use Apache Common Config(http://commons.apache.org/proper/commons-configuration/) as the implementation library, reference apache common config document for the detailed schema and usage.

| Configuration Item | Default Value | Description |
| ---------- | ---------- |-----------------|
|StorageEngine.Path | /home/y/var/pistachiostore/store | Path of the physical directory of data|
|StorageEngine.KC.RecordsPerPartition | 2000000 | Number of max records per partition |
|StorageEngine.KC.MemoryPerServer|640000000|Memory assigned for each partition in byes|
|LocalStoreEngine|KC|KC for KyotoCabinat, RocksDB or InMem|
|Pistachio.offsetGapThreadHold|3000|If behind this offset in WAL, partition blocks the next write requests to catch up|
|Pistachio.ZooKeeper.Server|localhost:2181|Zookeeper connection String|
|Profile.Kafka.TopicPrefix|PistachiosPartition.|Kafka topic prefix|
|Kafka.Broker|localhost:4443|Kafka broker list|
|kafka.soTimeout|30000|Kafka time out|
|kafka.bufferSize|65536|Kafka buffer size|
|data.interpreter||Implementation of com.yahoo.ads.pb.PistachioDataInterpreter to customize the logging of key and value|
|pistachio.partitioner||Implementation of com.yahoo.ads.pb.Partitioner to customize the partitioner|


### log4j.xml
Log4j config for server application.

### commandslog4j.xml
Log4j for CLI commands.