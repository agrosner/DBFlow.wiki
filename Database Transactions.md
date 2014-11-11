## Transaction Manager

```TransactionManager``` is the main class that manages batch DB interactions. It is useful for retrieving, updating, saving, and deleting lists of items. It wraps around the _native_ builder notation for SQL statements and makes it dead simple to perform database **Transactions**.

#### Example

Saving a list models. Instead of: 

```java

  new Thread() {
    @Override
    public void run(){
        database.beginTransaction();
        try {
            for(ModelClass model: models){ 
              model.save();
            }
            database.setTransactionSuccessful();
        } finally {
            database.endTransaction();
        }
    }
  }.start();

```

We use:

```java

TransactionManager.getInstance().save(ProcessModelInfo.withModels(models));

```

#### Table Transaction Manager

Also exists ```TableTransactionManager``` which simply stores the ```Model``` class and removes the need for any ```Class<ModelClass>``` parameter.

### Retrieving Models from the database

There are two concepts to learn about retrieval: **fetching** vs. **selecting**. _Fetching_ performs the _select_ on the ``DBTransactionQueue``, and when it completes the ```ResultReceiver``` will be called on the UI thread. A _select_ will be done on the current thread. While this is OK for simple database interactions, it's much better to perform these operations on the ``DBTransactionQueue`` so that other operations do not cause a "lock" of the main thread. 

```java
 
  // Just get all items from the table
  // You can even use Select and Where statements instead
  TransactionManager.getInstance().fetchAllFromTable(TestModel.class, new ResultReceiver<TestModel.class>() {
     @Override
    public void onResultReceived(List<TestModel> testModels) {
        // on the UI thread, do something here
    }
  }, condition1, condition2,..);

```

### Get a model by Id

The ```TransactionManager``` will do a lookup for the ```Model``` primary where query and let you look it up by passing in the ids of the object. They must be in the order of declaration:

```java

// retrieve immediatelty
TestModel testModel = Select.byId(TestModel.class, TestModel$Table.NAME); 

// Fetching so we do not block UI
TransactionManager.getInstance().fetchModelById(TestModel.class, resultReceiver, TestModel$Table.NAME);

```

### Conditions

To make SQL **WHERE** statements build-able and reusable, the ```ConditionQueryBuilder``` was born. It only pieces together ```Condition``` statements and converts the ```Model``` value into a database value for each ```Condition```. 

```java
  // Allows for the column name, the value of the column, also for a custom operator
  // To get the query, call ```getQuery()```
  ConditionQueryBuilder<TestModel> conditionQuery = new ConditionQueryBuilder<TestModel>(TestModel.class);
  conditionQuery.putCondition(columnName, value);
  conditionQuery.putCondition(columnName, operator, value);
  conditionQuery.putConditions(Condition.column(columnName).is(value), 
                               Condition.column(someOtherName).lessThan(5)); //etc...
  
```

##### Example

```java

  ConditionQueryBuilder<TestModel> conditionQuery = new ConditionQueryBuilder<TestModel>(TestModel.class).condition(Condition.column(columnName).greaterThan(value));

  // fetch all TestModels where columnName > value
  TransactionManager.getInstance().fetchFromTable(conditionQuery, new ResultReceiver<TestModel.class>() {
     @Override
    public void onResultReceived(List<TestModel> testModels) {
        // on the UI thread, do something here
    }
  });

  
```

### Batch Processing of ```Model```

For large operations that span hundreds of Models, the preferred method is to run it on the ``DBTransactionQueue``. This will queue up the operations on the same thread to mitigate synchronization locking and UI thread blocking.

For massive saving operations, the preferred saving method is through the ```DBBatchSaveQueue```. This will run a batch ``DBTransaction`` once the queue is full (default is 50 models and can be changed) on all of the Models at one time. If you are saving smaller amounts of items, or need them to save right away, the best option is to use regular save transactions. 

```ProcessModelInfo``` contains information about the request such as what models to act on, a listener for when we are done with them, and ```DBTransactionInfo```. This is solely to cut down on the method count in the ```TransactionManager```.

#### Example

```java

  ProcessModelInfo<SomeModel> processModelInfo = ProcessModelInfo<SomeModel>.withModels(models)
                                                                            .result(resultReceiver)
                                                                            .info(myInfo);
 
  TransactionManager.getInstance().saveOnSaveQueue(models);

  // or directly to the queue
  TransactionManager.getInstance().save(processModelInfo);

  // Updating only updates on the ``DBTransactionQueue``
  TransactionManager.getInstance().update(processModelInfo);

  TransactionManager.getInstance().delete(processModelInfo);

``` 

### Custom Transactions

There are a few ways to perform custom transactions.
  1. Extending ```BaseTransaction``` will require you to run something in ```onExecute()```. 

  ```java

    BaseTransaction<TestModel1> testModel1BaseTransaction = new BaseTransaction<TestModel1>() {
      @Override
      public TestModel1 onExecute() {
      // do something and return an object
        return testModel;
      }
    };

  ```
  2. ```BaseResultTransaction``` adds a simple ```ResultReceiver``` that gets invoked when completed with the ```TransactionResult```. 

  ```java
   
  BaseResultTransaction<TestModel1> baseResultTransaction = new BaseResultTransaction<TestModel1>(dbTransactionInfo, resultReceiver) {
    @Override
    public TestModel1 onExecute() {
      return testmodel;
    }
  };

  ```
  3. ```ProcessModelTransaction``` takes in a model and enables you to define how to process each individual model in the ```DBTransactionQueue```.

  ```java

  public class CustomProcessModelTransaction<ModelClass extends Model> extends ProcessModelTransaction<ModelClass> {

    public CustomProcessModelTransaction(ProcessModelInfo<ModelClass> modelInfo) {
        super(modelInfo);
    }

    @Override
    public void processModel(ModelClass model) {
        // process model class here!
    }
  }

  ```

  4. ```QueryTransaction``` has you implement a ```ResultReceiver<Cursor>```, where you can use the cursor in whatever way you what.
