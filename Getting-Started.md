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
  // Define the DB configuration here. 
  FlowManager.getInstance().initialize(context, myDBConfiguration);

  // if you're using multiple flow managers, you will need to initialize them here too
  mFlowManager.initialize(context, myDBConfiguration);

```

In your ```Application``` class's ```onTerminate()``` method, add this line:
```java
  // destroy references to a local flow manager
  mFlowManager.destroy();

  FlowManager.getInstance().destroy();

```

After configuration, we move our attention to [Building your database structure](https://github.com/agrosner/DBFlow/wiki/Building-your-database-structure)