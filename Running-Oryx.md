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

Run the three Layers with:

```bash
./run.sh --layer-jar oryx-batch-2.0.0-SNAPSHOT.jar --conf example.conf
...
./run.sh --layer-jar oryx-speed-2.0.0-SNAPSHOT.jar --conf example.conf
...
./run.sh --layer-jar oryx-serving-2.0.0-SNAPSHOT.jar --conf example.conf
```

These need not be on the same machine, but may be (if configuration specifies different
ports for the Batch and Speed Layer Spark web UI, and the Serving Layer API port).
The Serving Layer may be run on several machines.

That's all!

Trying the ALS Example
======================

If you've used the configuration above, you are running an instance of the ALS-based
recommender application.

Obtain the [http://grouplens.org/datasets/movielens/](GroupLens 100k) data set and find the
`u.data` file within. This needs to be converted to csv:

```bash
tr '\t' ',' < u.data > data.csv
```

You may wish to monitor the content of the input and update topic while it is in action. 
[[Cluster-Setup]] explains how to tail topics with `kafka-console-consumer`. The topics are
named `OryxInput` and `OryxUpdate` by default.

Push the input to a Serving Layer, with a local command line tool like `curl`:

```bash
curl -X POST -d @data.csv http://your-serving-layer:8080/ingest --header "Content-Type: text/csv"
```

_(More coming soon.)_
