This library "out-of-the-box" supports multiple databases. 

To enable multiple dbs we must:

  1. Enable multiple databases from the ```FlowManager```
  2. Create all the ```FlowManagers``` you need.
  3. For each configuration must have ```Model``` classes specified in the ```DBConfiguration.Builder```
  4. Model classes can **only** exist in one DB at a time.
  5. Happy multiple databases!

```java

  private FlowManager mManager;

  ....

  // always call before instantiating any of the managers!
  FlowManager.setMultipleDatabases(true);

  DBConfiguration.Builder configurationBuilder
                = new DBConfiguration.Builder().databaseName("database1").databaseVersion(1)
                .addModelClasses(TestModel1.class); 
        mManager = new FlowManager();
        mManager.initialize(configurationBuilder.create());

  DBConfiguration.Builder configurationBuilder2
                = new DBConfiguration.Builder().databaseName("database2").databaseVersion(2)
                .addModelClasses(TestModel2.class); 
        mManager2 = new FlowManager();
        mManager2.initialize(configurationBuilder2.create());


```