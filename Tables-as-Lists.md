In this library, ```FlowCursorList``` and ```FlowTableList``` were created to make database operations operate similarily to their counterparts (in order) ```BaseAdapter``` and ```List<? extends Model>```.

## Cursor List

A read-only cursor-backed object that provides caching of retrieved models used to display in a list. It contains methods very similiar to ```BaseAdapter``` such as ```getCount()``` and ```getItem(position)```. 

```java

  private class TestModelAdapter extends BaseAdapter {
    private FlowCursorList<TestModel1> mFlowCursorList;

    public TestModelAdapter(FlowCursorList<TestModel1> flowCursorList) {
      mFlowCursorList = flowCursorList;
    }

    @Override
    public int getCount() {
      return mFlowCursorList.getCount();
    }

    @Override
    public TestModel1 getItem(int position) {
      return mFlowCursorList.getItem(position);
    }

    @Override
    public long getItemId(int position) {
      return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
      return null;
    }
  }

  FlowCursorList<TestModel1> flowCursorList = new FlowCursorList<TestModel1>(true, TestModel1.class);
  TestModelAdapter modelAdapter = new TestModelAdapter(flowCursorList);

```

## Table List

A ```FlowTableList``` is java ```List``` implementation of managing a database table. All modifications affect the table in real-time. All modifications, by default, are immediate. If you wish to not run these on the main thread, call ```flowTableList.setTransact(true)```. Internally it uses a ```FlowCursorList``` to include all of it's existing functionality. 

```java

FlowTableList<TestModel1> flowTableList = new FlowTableList<TestModel1>(TestModel1.class);

// Deletes from the table and returns the item
TestModel1 model1 = flowTableList.remove(0);

// Saves the item back into the DB, updates if it already exists
flowTableList.add(model1);

// Updates the item in the DB
flowTableList.set(model1);

// Deletes the item in the DB
flowTableList.clear();
```