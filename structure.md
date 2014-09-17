## Creating your Database model

By default any class that implements the interface ```Model``` will be accounted for in the DB. Note that any model creation that occurs after the DB has been initialized has to go into [migrations](https://github.com/agrosner/DBFlow/wiki/migrations). There is the ```BaseModel``` class that you can extend if you prefer not to have to implement ```Model``` methods every time.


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

