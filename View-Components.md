https://docs.microsoft.com/en-us/aspnet/core/mvc/views/view-components?view=aspnetcore-2.1
* View components are similar to partial views, but they're much more powerful. View components don't use model binding, and only depend on the data provided when calling into it.
* View Component Functionality: 
1. Renders a chunk rather than a whole response.
1. Includes the same separation-of-concerns and testability benefits found between a controller and view.
1. Can have parameters and business logic.
1. Is typically invoked from a layout page.

* View component consists of two parts: 
1. the class (typically derived from ViewComponent) 
1. the result it returns (typically a view)

https://mariusschulz.com/blog/view-components-in-asp-net-core-mvc
* can think of a view component as a mini-controller—it’s responsible for rendering a chunk rather than a whole response
method looks for a Razor view in these two locations:
1. Views/Shared/Components/{ComponentName}/Default.cshtml
1. Views/{ControllerName}/Components/{ComponentName}/Default.cshtml

* View components can be rendered synchronously or asynchronously. 
* Can integrate with the dependency injection system of ASP.NET Core through constructor injection.

