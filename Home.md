## Legacy Change Log

This section will contain changes from other releases on the xx.xx version. For example if the library is at version 2.1.5, then all versions earlier than 2.1 will be shown here.

### 1.0.xx

#### 1.0.3

  1. Added ```JSONArrayModel```, which will operate on all items and backed by a ```JSONArray```
  2. ```@ContainerKey``` enables different key from a model container ```@Key``` field

#### 1.0.2
  1. Fixes issue in ```FlowCursorList``` that caused the cursor to reset everytime ```getItem(int)``` was called
  2. Fixes "DSC" to "DESC" for SQL orderby 