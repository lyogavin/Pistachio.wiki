## Create a Pistachio Cluster
As demonstrated in the below chart, Pistachio cluster is composed of a Zookeeper cluster, a Kafka cluster and a cluster of Pistachio servers. Zookeeper cluster manages the meta data, coordinate the distributed status like leader election. Kafka runs as the WAL service. Pistachio servers actually handle the data read and write, persist the data in local storage engine.
So setting up a Pistachio cluster needs to set up each components.

1. Set up Zookeeper cluster
Firstly we need to set up a Zookeeper cluster. Reference [Zookeeper website](http://zookeeper.apache.org/) for more info. Pistachio's interactions with Zookeeper is mainly in the cluster meta data management(Helix) and Kafka. So there is no too heavy interactions normally no need to specially configure Zookeeper cluster.  

2. Set up Kafka cluster
Kafka serves as the WAL service of Pistachio. All the data will be firstly persisted to WAL in Kafka, then the store request will be considered succeeded. So Kafka cluster's writing performance and data reliability will impact Pistachio's performance and reliability. Reference Kafka document(http://kafka.apache.org/documentation.html) for details of cluster set up.

3. Build or download the binary
Download the source code and build the binary by "mvn package" or download the pre-build binary.

4. Copy the whole directory to all the servers in the cluster.

5. Format the cluster
When set up the cluster for the first time, we need to run format cluster command.

Start the cluster
In bin directory there are 
