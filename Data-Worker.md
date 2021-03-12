# What is the data worker
The data worker is responsible for managing the operations of storing, retrieving and deleting data records.

# What does a data worker have to do
Several methods are needed from a data worker; these are defined on the data worker interface (IDataWorker). We will now take a look at each method and discuss what the intent of the method is.

## Write
The write method is intened to stage data ready to be commited to the data storage system. For example if storing data in a file the write method would write the message pack serialized data to the file stream but would not close the stream.
The write method is not intended to commit data to the store as there are some operations that might happen after write that means the data write should be discarded.
The write method should allow for data to be create new and update existing data if it exists.

``` csharp
Task<bool> Write<TDataType>(int id, TDataType data) where TDataType : DataEntity;
```

The Id is the id that the data manager has provided for the data in the default data worker this will be the Id property from the data object but other data managers may not use this as the Id when calling the write method.

## Commit
The commit method is intened to commit the staged data that has been propered by a write method call for the specific data id.