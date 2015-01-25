Oryx comes with an "app tier", implementations of actual Batch, Speed and Serving Layer 
logic for recommendation, clustering and classification. However, any implementation
may be used with Oryx. They can be mixed and matched too. For example, you could reimplement
the Batch Layer for ALS-related recommendation and instead supply this alternative
implementation while still using the provided ALS Serving and Speed Layers.

Creating an App
===============

In each case, creating a custom Batch, Speed or Serving Layer app amounts to implementing
one Java interface or Scala trait. These interfaces/traits are found in the `oryx-api` module
within the project.

|         | Java                                                   |
| -------:|:------------------------------------------------------ |
| Batch   | `com.cloudera.oryx.lambda.BatchLayerUpdate`            |
| Speed   | `com.cloudera.oryx.lambda.speed.SpeedModelManager`     |
| Serving | `com.cloudera.oryx.lambda.serving.ServingModelManager` |

|         | Scala                                                       | 
| -------:|:----------------------------------------------------------- | 
| Batch   | `com.cloudera.oryx.lambda.ScalaBatchLayerUpdate`            |
| Speed   | `com.cloudera.oryx.lambda.speed.ScalaSpeedModelManager`     |
| Serving | `com.cloudera.oryx.lambda.serving.ScalaServingModelManager` |

Building an App
===============

To access these interfaces/traits in your application, add a dependency on 
`com.cloudera.oryx:oryx-api`. The scope should be `provided`.

In Maven, this would mean adding a dependency like:

```XML
<dependencies>
  <dependency>
    <groupId>com.cloudera.oryx</groupId>
    <artifactId>oryx-api</artifactId>
    <scope>provided</scope>
    <version>2.0.0-SNAPSHOT</version>
  </dependency>
</dependencies>
```

A minimal skeleton project can be found at [example/](/OryxProject/oryx/tree/master/example).

Compile your code and create a JAR file containing only your implementation, and any supporting
third-party code. With Maven, this happens with `mvn package`.

Customizing an Oryx App
=======================

When deploying the prepackaged applications that come with Oryx, in some cases, it's possible
to supply additional implementations to customize their behavior. For example, the ALS recommender
application exposes a `com.cloudera.oryx.app.als.RescorerProvider` interface. 
These app-specific API classes are found in module `oryx-app-api`. Implementations of 
interfaces like these can be compiled, packaged and deployed in the same way described 
here for stand-alone applications.

```XML
<dependencies>
  <dependency>
    <groupId>com.cloudera.oryx</groupId>
    <artifactId>oryx-app-api</artifactId>
    <scope>provided</scope>
    <version>2.0.0-SNAPSHOT</version>
  </dependency>
</dependencies>
```

Deploying an App
================

Copy the resulting JAR file -- call it `myapp.jar` -- to the directory containing the
Oryx binary JAR file it will be run with.

Change your Oryx `.conf` file to refer to your custom Batch, Speed or Serving implementation 
class, as appropriate.

When running the Batch / Speed / Serving Layers, add `--app-jar myapp.jar` to the `run.sh`
command line.