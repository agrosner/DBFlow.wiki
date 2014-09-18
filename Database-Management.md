## Database Manager

```DatabaseManager``` is the main class that manages batch DB interactions. It is useful for retrieving, updating, saving, and deleting lists of items. It wraps around the _native_ builder notation for SQL statements and makes it dead simple to perform database **Transactions**.

### Retrieving Models from the database

There are two concepts to learn about retrieval: **fetching** vs. **selecting**. _Fetching_ performs the _select_ on the ``DBTransactionQueue``, and when it completes the ```ResultReceiver`` will be called on the UI thread. A _select_ will be done on the current thread. While this is OK for simple database interactions, it's much better to perform these operations on the ``DBTransactionQueue`` so that other operations do not cause a "lock" of the main thread. 

```java
 
  // Just get all items from the table
  // You can even use Select and Where statements instead
  DatabaseManager.getInstance().fetchAllFromTable(TestModel.class, new ResultReceiver<TestModel.class>() {
     @Override
    public void onResultReceived(List<TestModel> testModels) {
        // on the UI thread, do something here
    }
  });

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

  WhereQueryBuilder<TestModel> query = new WhereQueryBuilder<TestModel>(TestModel.class).param(columnName, ">", value);

  DatabaseManager.getInstance().fetchFromTableWithWhere(TestModel.class, new ResultReceiver<TestModel.class>() {
     @Override
    public void onResultReceived(List<TestModel> testModels) {
        // on the UI thread, do something here
    }
  }, query);

  
```