These are special kinds of ```Model``` that allow for some ```ModelObserver``` to be notified when a model has changed. The ```Mode``` corresponds to the method that was called: DEFAULT (save), DELETE, INSERT, & UPDATE.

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
    public void onModelChanged(FlowManager flowManager, TestNotifiableModel modelChanged, Mode mode) {
        // be careful to call save() as this will cause an infinite loop if not handled appropriately
    }

}

```


To listen for event changes call:

```java

TestNotifiableModel testModel = new TestNotifiableModel();
testModel.setName("myName");

// will notify our observer automatically, no configuration needed!
testModel.save();

```

if you wish to add/remove them dynamically add the ```@Ignore``` annotation and then:

```java

FlowManager manager = FlowManager.getManagerForTable(myModelObserver.getModelClass());
manager.addModelObserverForClass(myModelObserver);
manager.removeModelObserverForClass(myModelObserver);

```