## Creating your Database model

By default any class that implements the interface ```Model``` will be accounted for in the DB. Note that any model creation that occurs after the DB has been initialized has to go into [migrations](https://github.com/agrosner/DBFlow/wiki/Migrations). There is the ```BaseModel``` class that you can extend if you prefer not to have to implement ```Model``` methods every time.


### Sample Model

A few items to note:
  1. All ```Model```s MUST HAVE A DEFAULT CONSTRUCTOR. We will load the data into the ```Model``` and use the default constructor.
  2. Subclassing works as expected. As in it will gather all of the subclass fields and count those as rows in the current class's database. 
  3. Column names are defaulted to the field name, so if your fields change, specify a column name!
  4. If you wish to have a base class "ignored" by the model class searcher, then use the ```@Ignore``` annotation.

```java

public class TestModel extends BaseModel {

    // All tables must have a least one primary key
    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

    // By default the column name is the field name
    @Column
    private int randomNumber;

}

```

### Model Views

```ModelView``` are database view classes that operate similar to ```Model``` classes except they correspond to an Sqlite ```VIEW```. The fields must be identical to the fields in the model class depending on the ```WHERE``` clause.

These operate almost the same as models, except you cannot **INSERT**, **UPDATE**, or **DELETE**. They are read-only in SQLite. ```BaseModelView``` implements ```Model``` so that it can be used in other instances on equal footing. However some methods are disabled and throw exceptions such as ```save()```, ```delete()```, and ```update()```, since they are not allowed on Views. 

## Relational DB

### One-to-Many

In order to support **one-to-many**, create a method to retrieve the list of ```Model``` objects from the DB.

Following from our previous sample, here is our new class:

```java

public class TestManyModel extends BaseModel {

    // All tables must have a least one primary key
    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

    // This is the key from the other table we will use
    @Column
    private String testModelName;

}

``` 

The preferred method of retrieval is through **lazy-instantiation**. Adding this to the original class: 

```java

public class TestModel extends BaseModel {

    // All tables must have a least one primary key
    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

    // By default the column name is the field name
    @Column
    private int randomNumber;

    private List<TestManyModel> testManyModels;

    public List<TestManyModel> getTestManyModels() {
       if(testManyModels == null) {
         testManyModels = TransactionManager.getInstance().selectAllFromTableWithWhere(new WhereQueryBuilder<TestManyModels>(TestManyModels.class).param("testModelName", name));
       }
       return testManyModels;
    }
}

```

## One To One

Use the ```ColumnType.FOREIGN_KEY``` to enable **one-to-one** relationships. By default the ```DefaultForeignKeyConverter``` will store the primary key of the ```Model``` as a comma separated list. If this is not what you want to do, you can create your own ```ForeignKeyConverter```:

```java

  mFlowManager.getStructure().putForeignKeyConverterForClass(MyForeignKeyConverter.class);

```

In the original example, this field will load the foreign field up automatically when this model is loaded from the DB.

```java

public class TestModel extends BaseModel {

    // All tables must have a least one primary key
    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

    // By default the column name is the field name
    @Column(@ColumnType(ColumnType.FOREIGN_KEY))
    private TestListModel testListModel;

}

```

Now that you understand how the structure of the database is created, we explain how to do much more complicated operations in [Database Management](https://github.com/agrosner/DBFlow/wiki/Database-Management).