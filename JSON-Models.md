JSON models are **mirrors** to actual ```Model``` classes. They arise because instead of parsing the JSON, converting the data into a ```Model``` and then saving it using reflection, we _directly_ save the JSON to the database. This eliminates a layer of complexity and can potentially save a lot of time.

Please note that they come with these restrictions:
  1. They must reference an existing ```Model``` table from the same database that you define. 
  2. Currently, the library does not support nested ```JSONObject``` or ```JSONArray``` (yet).
  3. You cannot ```SELECT``` from the ```JSONModel``` class is it does not exist as a table. It implements ```Model``` as a convenience method to enable it to operate like a ```Model```.
  4. Make sure to reference the correct table as it will not know that it's the wrong table
  5. This is **NOT** a fully featured JSON parser inside an ORM database library. The ```Model``` class it references must have the same column name as the JSON keys that come in. 

## Example

```java

JSONModel<TestObject> jsonModel = new JSONModel<TestObject>(json, TestObject.class);

// constructs an insert or update query based on the JSON contents
jsonModel.save(false);

// deletes a model based on the JSON contents
jsonModel.delete(false);

```