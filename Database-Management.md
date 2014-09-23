## Transaction Manager

```TransactionManager``` is the main class that manages batch DB interactions. It is useful for retrieving, updating, saving, and deleting lists of items. It wraps around the _native_ builder notation for SQL statements and makes it dead simple to perform database **Transactions**.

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
  });

```

### Get a model by Id

The ```TransactionManager``` will do a lookup for the ```Model``` primary where query and let you look it up by passing in the ids of the object. They must be in the order of declaration:

```java

// retrieve immediatelty
TestModel testModel = TransactionManager.getInstance().selectModelById(TestModel.class, "name"); 

// Fetching so we do not block UI
TransactionManager.getInstance().fetchModelById(TestModel.class, resultReceiver, "name");

```

#### WhereQueryBuilder

To make SQL **WHERE** statements build-able and reusable, ```WhereQueryBuilder``` was born. It only contains the part of the SQL where **WHERE** begins. 

```java
  // Allows for the column name, the value of the column, also for a custom operator
  // To get the query, call ```getQuery()```
  new WhereQueryBuilder<TestModel>(TestModel.class).param(columnName, value);

  new WhereQueryBuilder<TestModel>(TestModel.class).param(columnName, ">", value);

  
```

##### Example

```java

  WhereQueryBuilder<TestModel> whereQuery = new WhereQueryBuilder<TestModel>(TestModel.class).param(columnName, ">", value);

  TransactionManager.getInstance().fetchFromTable(whereQuery, new ResultReceiver<TestModel.class>() {
     @Override
    public void onResultReceived(List<TestModel> testModels) {
        // on the UI thread, do something here
    }
  });

  
```

### Batch Saving + Updating Models

For large saving operations that span hundreds of Models, the preferred method is to save on the ``DBBatchSaveQueue``. This will run a batch ``DBTransaction`` once the queue is full (default is 50 models and can be changed) on all of the Models at one time. If you are saving smaller amounts of items, or need them to save right away, the best option is to use regular save operations. 

#### Example

```java
 
  TransactionManager.getInstance().saveOnSaveQueue(models);

  // or directly to the queue
  TransactionManager.getInstance().save(DBTransactionInfo.createSave(), models, resultReceiver);

  // Updating only updates on the ``DBTransactionQueue``
  TransactionManager.getInstance().update(DBTransactionInfo.createSave(), models, resultReceiver);

``` 

### Deletion

Deletes batch models with the ```WhereQueryBuilder``` or a list of models. 

### Custom Transactions

There are a few ways to perform custom transactions.
  1. Extending ```BaseTransaction``` will require you to run something in ```onExecute()```. 
  2. ```BaseResultTransaction``` adds a simple ```ResultReceiver``` that gets invoked when completed with the ```TransactionResult```. 
  3. ```ProcessModelTransaction``` takes in a model and enables you to define how to process each individual model in the ```DBTransactionQueue```.

Next is ```TypeConverter``` in [Type Conversion](https://github.com/agrosner/DBFlow/wiki/Type-Conversion)