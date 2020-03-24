## Inheritance
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/inheritance
* Inheritance enables you to create new classes that reuse, extend, and modify the behavior defined in other classes
* Parent class = base class, children classes = derived classes
* Note - a class can be both a base and a derived class
* If a base class declares a method as Virtual, a derived class can Override the method
* If a base class declares a method as Abstract, that method MUST BE OVERRIDDEN in any non-abstract class that directly inherits from that class. 

## Abstraction
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/abstract-and-sealed-classes-and-class-members
* Abstract classes are incomplete and must be implemented in a derived class.
* Sealed = prevents the inheritance of a class or certain class members that were previously marked virtual.
* An abstract class can NOT be instantiated.

## Polymorphism
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/polymorphism
* Polymorphism = the ability to have objects of a derived class treated as objects of a base class in places such as method parameters and collections or arrays. Therefore, the object's declared type is no longer the same as its run-time type. 
* Base classes can define and implement virtual methods; which can then be overridden by derived classes. 


## OOP
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/object-oriented-programming
* Access modifiers:
1. public - everyone
1. private - only that class
1. protected - only that class and its children
1. internal - only this assembly
1. protected internal - this assembly and any derived assemblies

