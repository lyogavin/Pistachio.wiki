There are mainly 3 configuration files located at "config" directory.

### pistachio.properties
pistachio.properties is the config file for all the main configurations of pitachio. We use Apache Common Config(http://commons.apache.org/proper/commons-configuration/) as the implementation library, reference apache common config document for the detailed schema and usage.

| Configuration Item | Default Value | Description |
| ------------- | ------------- |----|
|StorageEngine.Path | /home/y/var/pistachiostore/store | Path of the physical directory of data|
|StorageEngine.KC.RecordsPerPartition | 2000000 | Number of max records per partition |
|StorageEngine.KC.MemoryPerServer|640000000|Memory assigned for each partition in byes|
|Pistachio.offsetGapThreadHold|3000|Max Offset|

Pistachio.ZooKeeper.Server=mbus0001.pbp.bf1.yahoo.com:2181,mbus0002.pbp.bf1.yahoo.com:2181,mbus0003.pbp.bf1.yahoo.com:2181,mbus0004.pbp.bf1.yahoo.com:2181,mbus0005.pbp.bf1.yahoo.com:2181
Profile.Kafka.TopicPrefix=PistachiosPartition.
Kafka.Broker=kafka0001.pbp.bf1.yahoo.com:4443,kafka0002.pbp.bf1.yahoo.com:4443,kafka0003.pbp.bf1.yahoo.com:4443,kafka0004.pbp.bf1.yahoo.com:4443,kafka0005.pbp.bf1.yahoo.com:4443,kafka0006.pbp.bf1.yahoo.com:4443,kafka0007.pbp.bf1.yahoo.com:4443,kafka0008.pbp.bf1.yahoo.com:4443,kafka0009.pbp.bf1.yahoo.com:4443,kafka00010.pbp.bf1.yahoo.com:4443
kafka.soTimeout=30000
kafka.bufferSize=65536
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |