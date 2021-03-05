In this document we will walk you though using the OS file storage system that is offically supported by the PackDB project.

# Including the NuGet package
To start using PackDB you will need a .Net project that targets ether .net core app 3.1 (or higher) or .net standard 2.1 (or higher).
Then you will need to include the NuGet package from the NuGet Store here or from your own local NuGet Store. Alternativly you could build the solution and referance the DLLs manually but then you would need to keep track of the version of the project.

The packages you will need to follow this document are:
* PackDB.Core
* PackDB.FileSystem
The PackDB.FileSystem will automatically pull in PackDB.Core

# Setting some context
Though this document we will look at how to use PackDB to allow us to simple show how PackDB can be used we will need some data structure to work with for this document we will assume we are going to store some basic details about a person using the following C# data class:
``` csharp
public class Person
{
    public string FirstName {get; set;}
    public string LastName {get; set;}
    public int Age {get; set;}
}
```
This class represents data we would like to know about a person.

# First steps
The first thing you will need to do to use PackDB is get a DataManager created. But wait what is a DataManager well it's probably best to list what the data manager does rather than saying a data manager manages data which is just silly. 

## So what does a data manager allow us to do
Well a data manager allows us to do the following actions:
* Read
* Write
* Delete
* Restore
* and GetNextId
We will look at each of these actions later in the document.

Ok so now you know what a data manager can allow you to do hopefully you are thinking that nice and simple if not don't worry it will hopefully become clear as we go though.

## Creating a data manager
As we are using the FileSystem package there is a nice hand factory that creates a fully setup data manager for us although you could do it yourself but that is out of the scope of this document.
So using the factory you will do the following call:
``` csharp
DataManagerFactory.CreateFileSystemDataManager();
```
This is the quickest way to get a data manager that will store data in the file system.

So at this point you might wonder where will it store the data? Well my default as we didn't use any overloads of the factory the data is stored in a folder called "Data" simple enough right.
But you don't want your data in a folder called Data well you can use one of the factory method overloads and set the dataFolder argument to the location you want your data to be stored (this location is relative to the application unlesss you use an absolute path).

With that you have a data manager that stores data in a location of your choice wonderful.

## Dependancy injection (DI)
Some applications such as ASP.net you will want to use DI to inject your data manager into where ever you might need it this can be done simple by using the IDataManager interface and setting up your IoC (inversion of control) system to resolve IDataManager to your data manager from the factory.

In ASP.net core this might look like this:
``` csharp
services.TryAdd(ServiceDescriptor.Singleton<IDataManager>(provider => DataManagerFactory.CreateFileSystemDataManager()));
```
The DataManager is best as a Singleton as it manages cross transaction data storage requests blocking access to files when multiple transactions are working on the same data to stop conflict. If you want to change how locking is done you would need to replace the default SemaphoreFactory (see documentation n extending).

# Next steps
Now we have a data manager we can look at how you might use it. From this point on we will assume the data manager is stored in a property called `_dataManager`.

## Writing data
We will start by looking at how we can get our person data class to be stored. To do this we will need to write the following code:
``` csharp
var success = _dataManager.Write(new Person
{
    Firstname = "Jane",
    Lastname = "Doe",
    Age = 32
});
```
However this will not actually work yet we first need to edit the Person class to now look like this:
``` csharp
public class Person : DataEntity
{
    [Key(2)]public string FirstName {get; set;}
    [Key(3)]public string LastName {get; set;}
    [Key(4)]public int Age {get; set;}
}
```
So what we have done here is inherit from DataEntity which is part of PackDB.Core and allows the class to be marked as a message pack object which is needed for message pack to serialize your data. DataEntity also has a property called Id which is an int and this Id is integral to how data is managed by the data manager.
The Key attribute is also a MessagePack concept that PackDB has inherited. This Key attribute can be set with a number or a string but numbers result in smaller data sizes. The numbers start at 2 as 1 is already assigned to Id in DataEntity.

Now we have changed the Person data class we can change our code that is calling the write method to this:
``` csharp
var success = _dataManager.Write(new Person
{
    Id = 1,
    Firstname = "Jane",
    Lastname = "Doe",
    Age = 32
});
```
Still nice and simple and easy to use.

If you where to now run your application and trigger this code you would see in the data folder (or the location you set for your data manager) a subfolder called "Person" (this is taken from the name of the class) and a file called "1.data". You have now stored your first PackDB file.

If you now run your application again without deleting the file then the data will be overridden everytime you trigger the write action so updating data is as simple as calling write.

The write method returns a true when the saving the data was successful and false if it fails.

## Reading data
There are three ways to read data with PackDB we will look at each one seperatly.

### Read by Id
The first way to read your data out of PackDB is to use the Read method passing in a single Id this method will then return ether the data object populated with the data stored in the file for that Id or null.

So to read the data we stored in the write section we can do the following:
``` csharp
var personData = _dataManager.Read<Person>(1);
```
We can then use the data that was stored or update the values and then write the data back.

### Read multiple by Id
The next way is to read more than one set of data back at once to do this you can just provide the read method with an IEnumerable<int> of Ids you want to load and the data manager should return an IAsyncEnumerable of your data type back.

So if we had three person records stored in our example we could get all three with the following:
``` csharp
var people = dataManager.Read<Person>(new []{1,2,3});
```
Then we could iterate over these like so:
``` csharp
await foreach (var person in people)
{
    //Some code to handle the data
}
```

### Read Index

## Deleting

## Restoring

## Getting the next Id
