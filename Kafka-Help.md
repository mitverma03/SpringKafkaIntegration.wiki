To start with Kafka, also require zookeeper, 

Apache ZooKeeper is a service used by a cluster (group of nodes) to coordinate between themselves and maintain shared data with robust synchronization techniques. ZooKeeper is itself a distributed application providing services for writing a distributed application.

## update setting as below:
-change 'dirPath' in "D:\kafka_2.12-2.3.1\config\zookeeper.prop"
-changes in "D:\kafka_2.12-2.3.1\config\server.prop"
	log.dirs=C:\kafka_logs 

	offsets.topic.num.partitions = 1 
	offsets.topic.replication.factor = 1 
	min.insync.replicas=1 
	default.replication.factor = 1

-set Environment path  : D:\kafka_2.12-2.3.1\bin\windows;	

### -To start Zookeeper:
\kafka_2.11-1.0.0\bin\windows>zookeeper-server-start.bat ../../config/zookeeper.properties

### -To start kafka server :
C:\kafka_2.11-1.0.0>.\bin\windows\kafka-server-start.bat .\config\server.properties	

-From bin/windows open cmd
 ### -create Topic

    kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test

 ### -check available topics

    kafka-topics.bat --list --zookeeper localhost:2181

 ### -start producer

    kafka-console-producer.bat --broker-list localhost:9092 --topic test

 ### -start consumer

    kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic test --from-beginning
