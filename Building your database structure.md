## Creating your Database model

By default any class that implements the interface ```Model``` will be accounted for in the DB. Note: any changes to the DB after the DB has been initialized for version 1 has to go into [migrations](https://github.com/agrosner/DBFlow/wiki/Migrations). 

The ```BaseModel``` class provides the default implementation for ```Model```. The philosophy behind using an interface instead of abstract class is to allow the developer greater flexibility in the model objects. Also this can eliminate the need for relying on a base class for your objects, and add database functionality to subclasses of already existing objects without needing to create a wrapper class. 

### Sample Model

A few items to note:
  1. All ```Model``` **MUST HAVE A DEFAULT CONSTRUCTOR**. We will load the data into the ```Model``` and use the default constructor.
  2. Subclassing works as one would expect: the library gathers all inherited fields annotated with ```@Column``` and count those as rows in the current class's database. _Note: If you request an option to turn this off, I may add that in a further release._ 
  3. Column names are defaulted to the field name, so if your fields change, specify a column name!
  4. If you wish to have a any class "ignored" by the model class searcher, then use the ```@Ignore``` annotation.

```java
@Ignore
public class TestModel extends BaseModel {

    // All tables must have a least one primary key
    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

    // By default the column name is the field name
    @Column
    private int randomNumber;

}

```

### Views

```ModelView``` are database view classes that operate similar to ```Model``` classes except they correspond to an Sqlite ```VIEW```. The fields must be identical to the fields in the model class depending on the ```WHERE``` clause.

These operate almost the same as models, except you cannot **INSERT**, **UPDATE**, or **DELETE**. They are read-only in SQLite. ```BaseModelView``` implements ```Model``` so that it can be used in other instances on equal footing. However some methods are disabled and throw exceptions such as ```save()```, ```delete()```, and ```update()```, since they are not allowed on Views. 

## Relational DB

### One-to-Many

In order to support **one-to-many**, create a method to retrieve the list of ```Model``` objects from the DB.

Following from our previous sample, the preferred method of retrieval is through **lazy-instantiation**. Adding this to the original class: 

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
         testManyModels = TransactionManager.getInstance().selectAllFromTable(TestManyModels.class, 
                          Condition.column("testModelName").is(name));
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

In order to do anything powerful with these model objects, we explain how to do much more complicated operations in [Database Management](https://github.com/agrosner/DBFlow/wiki/Database-Management).