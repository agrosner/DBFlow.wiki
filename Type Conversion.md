Type converters enable fields within a ```Model``` that are not necessarily database-typed. They convert the value of the field into a database type in the way that you can define. They also define the way that when a ```Model``` is loaded, we recreate the field using the converter. ```FlowManager``` will automatically search for these classes and add them if they exist in a path from the ```ModelPathManager```.

Here is the implementation of ```LocationConverter``` included in this library:

```java

  // First type param is the type that goes into the database
  // Second type param is the type that the model contains for that field.
  public class LocationConverter implements TypeConverter<String,Location> {
    @Override
    public Class<String> getDatabaseType() {
        return String.class;
    }

    @Override
    public Class<Location> getModelType() {
        return Location.class;
    }

    @Override
    public String getDBValue(Location model) {
        return String.valueOf(model.getLatitude()) + "," + model.getLongitude();
    }

    @Override
    public Location getModelValue(String data) {
        String[] values = data.split(",");
        if(values.length < 2) {
            return null;
        } else {
            Location location = new Location("");
            location.setLatitude(Double.parseDouble(values[0]));
            location.setLongitude(Double.parseDouble(values[1]));
            return location;
        }
    }
  }

```

To add one to the ```FlowManager```

```java

FlowManager.getInstance().putTypeConverterForClass(MyTypeConverter.class);

// or for a different manager for different DB
mManager.putTypeConverterForClass(MyTypeConverter.class);

```