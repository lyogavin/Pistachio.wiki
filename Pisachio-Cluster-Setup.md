# Create a stand alone single box environment
TBA
# Create a Pistachio Cluster
As demonstrated in the below chart, Pistachio cluster is composed of a Zookeeper cluster, a Kafka cluster and a cluster of Pistachio servers. Zookeeper cluster manages the meta data, coordinate the distributed status like leader election. Kafka runs as the WAL service. Pistachio servers actually handle the data read and write, persist the data in local storage engine.
So setting up a Pistachio cluster needs to set up each components.

## Set up Zookeeper cluster
Firstly we need to set up a zookeeper cluster. Reference [Zookeeper website](http://zookeeper.apache.org/) for more info. Pistachio's interactions with Zookeeper is mainly for data partition management which is mainly handled by Helix, and for Kafka

## Set up Kafka cluster

