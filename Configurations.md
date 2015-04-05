There are mainly 3 configuration files located at "config" directory.

### pistachio.properties
pistachio.properties is the config file for all the main configurations of pitachio. We use Apache Common Config(http://commons.apache.org/proper/commons-configuration/) as the implementation library, reference apache common config document for the detailed schema and usage.

| Configuration Item | Default Value | Description | Client/Server Side |
| ---------- | ---------- |-----------------|-----|
|StorageEngine.Path | /home/y/var/pistachiostore/store | Path of the physical directory of data|Server|
|StorageEngine.KC.RecordsPerPartition | 2000000 | Number of max records per partition |Server|
|StorageEngine.KC.MemoryPerServer|640000000|Memory assigned for each partition in byes|Server|
|LocalStoreEngine|KC|KC for KyotoCabinat, RocksDB or InMem|Server|
|Pistachio.offsetGapThreadHold|3000|If behind this offset in WAL, partition blocks the next write requests to catch up|Server|
|Pistachio.ZooKeeper.Server|localhost:2181|Zookeeper connection String|Both|
|Profile.Kafka.TopicPrefix|PistachiosPartition.|Kafka topic prefix|Both|
|Kafka.Broker|localhost:4443|Kafka broker list|Both|
|kafka.soTimeout|30000|Kafka time out|Both|
|kafka.bufferSize|65536|Kafka buffer size|Both|
|data.interpreter||Implementation of com.yahoo.ads.pb.PistachioDataInterpreter to customize the logging of key and value|Both|
|Pistachio.Processor.JarPath||Copy the jar of the data processor to all the servers, and specify the path here|Client|
|Pistachio.Processor.ClassName||the class name for the data processor|Client|
|Pistachio.StoreCallback.JarPath||Copy the jar of the store callback to all the servers, and specify the path here|Client|
|Pistachio.StoreCallback.ClassName||the class name for the store callback|Client|
|pistachio.partitioner||Implementation of com.yahoo.ads.pb.Partitioner to customize the partitioner|Client|
|IgnoreHistoryWhenNoOffsetFoundInStore|false|When there's no offset in DB, mostly in new db, if consume from the latest offset in kafka or the earlist|Server|
|Pistachio.DoNothing|false|If direct respond without doing anything for all the incoming requests to test throughput|Server|

### log4j.xml
Log4j config for server application.

### commandslog4j.xml
Log4j for CLI commands.