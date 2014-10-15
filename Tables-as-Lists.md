In this library, ```FlowCursorList``` and ```FlowTableList``` were created to make database operations operate similarily to their counterparts (in order) ```BaseAdapter``` and ```List<? extends Model>```.

# Cursor List

A read-only cursor-backed object that provides caching of retrieved models used to display in a list. It contains methods very similiar to ```BaseAdapter``` such as ```getCount()``` and ```getItem(position)```. 