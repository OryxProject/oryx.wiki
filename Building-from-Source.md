Requirements
============

Building from source requires:

- [`git`](http://git-scm.com/), or an IDE that supports Git
- [Apache Maven](http://maven.apache.org/) 3.2.1 or later
- [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (not just JRE) 7 or later

Some or all of these may already be installed on your development machine.

Building
========

Clone the repository from GitHub in your desired local directory, which will create `oryx`. Build it:

```bash
git clone https://github.com/OryxProject/oryx.git
cd oryx
mvn -DskipTests package
```

This will build the following binaries:

- Batch Layer: `oryx-batch/target/oryx-batch-x.y.z.jar`
- Speed Layer: `oryx-speed/target/oryx-speed-x.y.z.jar`
- Serving Layer: `oryx-serving/target/oryx-serving-x.y.z.jar`

... where `x.y.z` is the current version string, like `2.0.0-SNAPSHOT`.

Java 8
------

To configure the build to use Java 8, add `-Pjava8` to build and test commands here.

Platform Only
-------------

The default build includes end-to-end ML applications based on Spark MLlib and other
libraries. To build only the lambda tier and ML tier, for use with your own app, disable
the `app-tier` profile: `-P!app-tier`. Note that in `bash`, `!` is reserved, so you may
need to add `-P\!app-tier`.

Testing
=======

`mvn test` runs all unit tests. `mvn verify` will run all integration tests too, which takes
significantly longer.

Developing from Source
======================

Note that if you are interested in developing on Oryx, you should probably 
[fork this repository](https://help.github.com/articles/fork-a-repo) and then work on 
your own fork, so that you can submit pull requests with changes.