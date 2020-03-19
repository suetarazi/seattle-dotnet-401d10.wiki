https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes

* A class is a reference type
* It needs to be created with the _new_ operator
* It is preceded by the access level it has (ex. public)
* A class defines a type of object
* An object is a concrete entity based on a class (or an instance of the class) 
* Classes support inheritance

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors
* Whenever a class is created, its constructors (exist to set default values, limit instantiations and write code that's easy to read) are called. 
* If you don't provide a constructor, C# creates one by default and uses an implicit parameterless constructor. 
* Constructors can create new objects, or can be static constructors that initialize static members of that type. 

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties
* Property = a member that provides a flexible mechanism to read, write or compute the value of a private field. 
* Accessors: Can be either get or set
* Value is the key

https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals
* The Garbage Collector serves as an automatic memory manager. It does 4 things:
1. saves you from having to manually allocate memory
1. allocates objects on the managed heap
1. reclaims objects that are not being used anymore and clears their memory
1. provides memory safety by not allowing objects to use the contents of other objects



