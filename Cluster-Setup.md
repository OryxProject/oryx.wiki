Requirements
============

- Java 7 or later (JRE only is required) (_In the near future, Java 8 may be required_)
- A Hadoop cluster running the following components:
    - Apache Hadoop 2.5.0 or later
    - Apache Zookeeper 3.4.5 or later
    - Apache Kafka 0.8.1.1 or later
    - Apache Spark 1.2.0 or later
    
[CDH](http://www.cloudera.com/content/cloudera/en/products-and-services/cdh.html) 
5.3.0 and later meet these requirements, although any Hadoop distribution with these
components should work fine. While the rest of the instructions will refer to a CDH 5.3.0+ 
distribution, this is not a requirement.
    
A single-node cluster can be sufficient, although running all of these components on one machine
may require a reasonable amount of RAM.

Cluster Setup
=============

Install and configure the Hadoop cluster normally. The following services need to be enabled: 

- HDFS
- YARN
- Zookeeper
- Kafka
- Spark (on YARN)

Note that for CDH, Kafka is available as a "CLABS 1.0.0" parcel from 
[Cloudera Labs](http://www.cloudera.com/content/cloudera/en/developers/home/cloudera-labs/apache-kafka.html).

Determine the (possibly several) Kafka brokers that are configured in the cluster, under Instances,
and note their hosts and port. The port is typically 9092. Same for the Zookeeper servers; the default
port here is 2181. Default ports will be used in subsequent examples.
 
Where a Kafka broker or Zookeeper server is called for, you can and should specify a comma-separated
list of `host:port` pairs where there are multiple hosts. Example: `your-zk-1:2181,your-zk-2:2181`.
 
Also note whether your Zookeeper instance is using a chroot path. This is simply a path suffixed
to the `host:port`, like `your-zk:2181/your-chroot`.
For example in CDH, Kafka uses a `/kafka` chroot, and subsequent examples will
use this chroot. You can omit this if you are not using a chroot.

Note: if you have multiple Zookeeper servers, and a chroot, only add the chroot once, at
the end: `your-zk-1:2181,your-zk-2:2181/kafka`

Verifying Kafka (Optional)
==========================

To quickly verify that Kafka and ZK are running correctly:

```bash
kafka-topics --create --zookeeper your-zk:2181/kafka \
  --replication-factor 1 --partitions 1 --topic test
kafka-console-consumer --zookeeper your-zk:2181/kafka \
  --topic test --from-beginning
```
_If using the CLABS parcel, ignore a warning about being denied permission to create a 
logs directory. It is a known issue in 1.0.0._

In another console, take any text file (here `data.csv`) and send it to the topic:

```bash
cat data.csv | kafka-console-producer \
  --broker-list your-kafka-broker:9092 --topic test 
```

You should see the contents of the text file echoed onto the other consumer's console soon thereafter.

Delete the test topic when done.
 _Note: this won't work until Kafka 0.8.2, and a CLABS distribution later than 1.0.0._

```bash
kafka-topics --delete --zookeeper your-zk:2181/kafka --topic test
```

Configuring Kafka
=================

Oryx will use two Kafka topics for data transport. One carries input data to the batch and
Speed Layer, and the other carries model updates from there on to the Serving Layer. The default
names of these topics are "OryxInput" and "OryxUpdate" respectively. They need to be
created before Oryx is started. Each should have one partition. Replication factor can be any
value, but 3 is recommended

```bash
kafka-topics --create --zookeeper your-zk:2181/kafka \
  --replication-factor 3 --partitions 1 --topic OryxInput
...
Created topic "OryxInput".

kafka-topics --create --zookeeper your-zk:2181/kafka \
  --replication-factor 3 --partitions 1 --topic OryxUpdate
...
Created topic "OryxUpdate".
```

You may need to configure the retention time for one or both topics. In particular,
it's typically important to limit the retention time for the update topic, since the Speed
and Serving Layer read the entire topic from the start on startup to catch up. Setting it
to twice the Batch Layer update interval is a good start. For example, to set it to 2 days
(2 * 24 * 60 * 60 * 1000 = 172800000 ms):

```bash
kafka-topics --zookeeper your-zk:2181/kafka --alter --topic OryxUpdate \ 
  --config retention.ms=172800000
```

This is not as important for the input topic, which is not re-read from the beginning.

Running Oryx
============

_This is a temporary, manual process for distributing and running the binaries._

Build (see [[Building-from-Source]]) or otherwise obtain binaries for the Oryx Batch, Speed 
and Serving Layer. Copy them to machines that are part of the Hadoop cluster. 
They may be deployed on different machines, or on one for purposes of testing. 
The Speed and Batch Layers should run on at most one machine, each. The Serving Layer 
can run on many.

Copy the scripts in `bin/` to the same directory as the binary on each machine.

Create a configuration file for your application. You may start with the example in 
[conf/als-example.conf](/OryxProject/oryx/blob/master/conf/als-example.conf). Modify 
host names, ports and directories. In particular, choose data and model directories on HDFS
that exist and will be accessible to the user running Oryx binaries.

Copy this config file as `example.conf` to the same directory as binaries and script 
on each machine.

Run the Batch Layer with:

```bash
./run.sh --layer-jar oryx-batch-2.0.0-SNAPSHOT.jar --conf example.conf
```

Likewise for the Speed and Serving Layers.

_(More coming soon.)_
