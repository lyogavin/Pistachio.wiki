## Set up a Pistachio Cluster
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
When set up the cluster for the first time, we need to run format_cluster.sh command to format the cluster. It'll decide the partition allocations and set up the meta data in Kafka and Helix.

    * Here is the usage format of this command:
    * `format_cluster.sh format [comma separated cluster host list] [number of partitions] [number of replicas] [optional kafka zookeeper path]`

    * format_cluster.sh also requires the zookeeper and kafka info to be presented in the configuration file. This command can be ran from any server of this cluster.

    * The host list, number of partitions and replicas are one-time setting. They can't be changed later after the cluster format. After format you can use "format_cluster.sh info" to get the configuration info used in the format.

6. Start the cluster
Last step is to run `"start_server.sh"` from all the servers to start the cluster. 
