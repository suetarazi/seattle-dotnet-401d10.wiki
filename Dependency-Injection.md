https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-3.1
* A dependency is any object that another object requires. 
* Dependency injection allows for:
1. The use of an interface or base class to abstract the dependency implementation.
1. Registration of the dependency in a service container. ASP.NET Core provides a built-in service container, IServiceProvider. Services are registered in the app's Startup.ConfigureServices method.
1. Injection of the service into the constructor of the class where it's used. The framework takes on the responsibility of creating an instance of the dependency and disposing of it when it's no longer needed.

https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design#the-repository-pattern
* Describes the infrastructure persistent layer
* Define one repo per aggragate
* Enforce one aggregate root per repo
* allows you to easily test your application with unit tests

https://canvas.instructure.com/courses/1844381/discussion_topics/8476788 - Repository Design Pattern article
*the repository pattern have two purposes
1. it is an abstraction of the data layer 
1. it is a way of centralising the handling of the domain objects.

