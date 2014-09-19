These are special kinds of ```Model``` that allow for some ```ModelObserver``` to be notified when a model has changed.

### Example

Take this ```TestNotifiableModel```

```java

public class TestNotifiableModel extends BaseNotifiableModel {

    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

}

```

And take this ```TestModelObserver```

```java

public class TestModelObserver implements ModelObserver<TestNotifiableModel> {

    @Override
    public Class<TestNotifiableModel> getModelClass() {
        return TestNotifiableModel.class;
    }

    @Override
    public void onModelChanged(FlowManager flowManager, TestNotifiableModel modelChanged) {
        // be careful to call save() as this will cause an infinite loop if not handled appropriately
    }

}

```