These are special kinds of ```Model``` that allow for some ```ModelObserver``` to be notified when a model has changed. The ```Mode``` corresponds to the method that was called: DEFAULT (save), DELETE, INSERT, & UPDATE.


### Example

Create a ```FlowContentObserver```

```java

FlowContentObserver observer = new FlowContentObserver();

// registers for callbacks from the specified table
observer.registerForContentChanges(MyTable.class);

// call this to release itself from content changes
observer.unregisterForContentChanges();
```

Take this ```TestNotifiableModel```

```java

public class TestNotifiableModel extends BaseModel {

    @Column(@ColumnType(ColumnType.PRIMARY_KEY))
    private String name;

}

```

And take this ```TestModelObserver```

```java

 FlowContentObserver.ModelChangeListener modelChangeListener = new FlowContentObserver.ModelChangeListener() {
            @Override
            public void onModelChanged() {
                // called in SDK<14
            }

            @Override
            public void onModelSaved() {
                
            }

            @Override
            public void onModelDeleted() {
                
            }

            @Override
            public void onModelInserted() {
               
            }

            @Override
            public void onModelUpdated() {
                
            }
        };

```


To listen for event changes call:

```java

observer.addModelChangeListener(modelChangeListener);

TestNotifiableModel testModel = new TestNotifiableModel();
testModel.setName("myName");

// will notify our observer automatically, no configuration needed!
testModel.insert(async);
testModel.update(async);
testModel.save(async);
testModel.delete(async);

// when done with listener
observer.removeModelChangeListener(modelChangeListener);

```
