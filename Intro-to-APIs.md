https://codefellows.github.io/code-401-dotnet-guide/Resources/UserSecrets.html
* clear step by step instructions to add UserSecrets, which allows you to get rid of your appsettings.Json file and move the db connection to a more secure location.
* Remember to update .AddEnvironmentalVariables()

https://www.youtube.com/watch?v=aIkpVzqLuhA&feature=youtu.be
* An excellent video: Intro to APIs

https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions-1/unit-testing/creating-unit-tests-for-asp-net-mvc-applications-cs
* A tutorial to to build unit tests for MVC controller actions via the following:
1. how to verify whether the right view is returned by a controller action. How to use the ViewResult.ViewName property to verify the name of a view.
1. How you can test the contents of View Data. How to check whether the right product was returned in View Data after calling a controller action.
1. How you can test whether different types of action results are returned from a controller action. How to test whether a controller returns a ViewResult or a RedirectToRouteResult.

https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/testing?view=aspnetcore-2.1
* Automated tests can detect errors before the app is deployed to production
* When unit testing controller logic, only the contents of a single action are tested, not the behavior of its dependencies or of the framework itself.


https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-2.1&tabs=visual-studio
* A detailed tutorial of steps to create a web API using .NET:
1. Create a web API project.
1. Add a model class and a database context.
1. Add a controller.
1. Add CRUD methods.
1. Configure routing and URL paths.
1. Specify return values.
1. Call the web API with Postman.

![Schema of API design](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api/_static/architecture.png?view=aspnetcore-2.1)
