Model Containers (```ModelContainer```) are **mirrors** to actual ```Model``` classes. Instead of parsing the data from a map, JSON object, or other form of data, converting the data into a ```Model``` and then saving it using reflection, we _directly_ save it to the database using a ```Model``` blueprint. This eliminates a layer of processing and is much more efficient.

Please note that they come with these restrictions:
  1. They must reference an existing ```Model``` table from the same database that you define. 
  2. You cannot ```SELECT``` from any ```ModelContainer``` class is it does not exist as a table. It implements ```Model``` as a convenience method to enable it to operate like a ```Model```.
  3. Make sure to reference the correct table as it will not know that it's the wrong table
  4. This is **NOT** a fully featured JSON/Map/Object parser inside an ORM database library. The ```Model``` class it references must have the same column name as the JSON keys that come in. 

## Example

```java

JSONModel<TestObject> jsonModel = new JSONModel<TestObject>(json, TestObject.class);

// constructs an insert or update query based on the JSON contents
jsonModel.save(false);

// deletes a model based on the JSON contents
jsonModel.delete(false);

```