
https://docs.microsoft.com/en-us/aspnet/core/mvc/overview?view=aspnetcore-2.2

ASP.NET Core MVC is a rich framework for building web apps and APIs using the Model-View-Controller design pattern. It  is a lightweight, open source, highly testable presentation framework optimized for use with ASP.NET Core.

MVC - used for separation of concerns: user requests are routed to a Controller -> Model performs user actions/retrieves results of queries -> Controller chooses the View to display to the user and passes along any data from the Model.

* View: responsible for presenting content through UI. Use Razor view engine to embed .NET code into HTML.
* Controller: the components that handle the interaction (between the user and between the model). Controller is the initial entry point and 'controls' how the app responds given a request.

The following tutorial is a helpful place to start:
https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/?view=aspnetcore-3.1