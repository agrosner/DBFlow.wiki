# DB Migrations made easy!

Whenever you modify the DB schema you need to increment the DB version through the ``DBConfiguration``. Also you need to add a ```Migration``` to the configuration or define the migration via ```/assets/migrations/{versionName.sql}```. 

The base class, ```BaseMigration``` provides a very simple class to execute your migration:

```java

Migration migration = new BaseMigration(correspondingDBVersion) {
  @Override
  public void migrate(SQLiteDatabase database) {
    // execute a migration here!
  }
};

```

## Adding Columns

Here is an example of adding a column to the DB: 

Say we have the original example class:

```java

public class TestModel extends BaseModel {

    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

    @Column
    private int randomNumber;
}

```

Now we want to **add** a column to this table. We have two ways:

1. Put the SQL statement 
```ALTER TABLE TestModel ADD COLUMN timestamp INTEGER;``` in a {dbVersion.sql} file in the assets directory. If we need to add any other column, we have to add more lines. 

2. Through a ```Migration```:

```java

        FlowManager flowManager = FlowManager.getManagerForTable(TestModel1.class)();

        // Simple ALTER TABLE migration wraps the statements into a nice builder notation
        AlterTableMigration<TestModel> alterTableMigration =
                new AlterTableMigration<TestModel>(TestModel.class, 2)
                .addColumn(Long.class, "timestamp");

        // Add migration to the configuration
        DBConfiguration configuration = new DBConfiguration.Builder()
                .databaseName("test")
                .databaseVersion(2)
                .addMigrations(alterTableMigration)
                .create();

        flowManager.initialize(this, configuration);

```

## Updating Columns

```java

// UPDATE TestModel SET deviceType = "phablet" WHERE screenSize > 5.7 AND screenSize < 7;
UpdateTableMigration<TestModel> updateTableMigration =
                new UpdateTableMigration<TestModel>(TestModel.class, 2)
                       .set(Condition.column("deviceType").is("phablet")).where(Condition.column("screenSize").greaterThan(5.7),
                                                         Condition.column("screenSize").lessThan(7));


```