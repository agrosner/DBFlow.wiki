## Using Gradle

This project is meant to be used with gradle and thus I will explain how to set the project up.

In your build.gradle:

```groovy

dependencies{
  // assuming the project is locally in /ProjectRoot/Libraries/DBFlow
  compile(':Libraries:DBFlow')

  // Available on Maven Central soon!
  // Replace 1.xx.xx with the correct version
  compile "com.github.agrosner:DBFlow:1.xx.xx"
}

```

## Configuring The Library

In your ```Application``` class's ```onCreate()``` method, add this line:

```java
  // Initialize ONLY with application context as this is a strong reference!
  FlowManager.setContext(context);
  // Define the DB configuration here. 
  FlowManager.getInstance().initialize(myDBConfiguration);

  // if you're using multiple flow managers, you will need to initialize them here too
  FlowManager.setMultitable(true);
  mFlowManager.initialize(myDBConfiguration);

```

In your ```Application``` class's ```onTerminate()``` method, add this line:
```java
  // destroy references to a local flow manager
  mFlowManager.destroy();

  FlowManager.getInstance().destroy();

```

## Prepopulated Databases

To use prepopulated DBs, it is _very_ simple. Just put your database in the ```/assets/{databasename}.db``` location and Flow will handle the _smooth_ transition. The DB name **needs** to be the same name as what your ```DBConfiguration``` databaseName for the ```FlowManager``` is named.

Please note that this will cause duplication of the database as it will be packaged in the assets directory along with the copy in ```/data/data/yourpackage/databases```. 

After configuration, we move our attention to [Building your database structure](https://github.com/agrosner/DBFlow/wiki/Building-your-database-structure)