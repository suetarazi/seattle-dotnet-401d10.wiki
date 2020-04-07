https://docs.microsoft.com/en-us/aspnet/core/mvc/views/layout?view=aspnetcore-2.1
* Razor Pages are in the Pages folder.
* Controllers with views uses a Views folder for views.
* Need to call RenderBody and RenderSection
* Can use dependency injection via the _ViewImports file, which supports the following directives:
1. @addTagHelper
1. @removeTagHelper
1. @tagHelperPrefix
1. @using
1. @model
1. @inherits
1. @inject

https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/intro?view=aspnetcore-2.1
* Tag Helpers enable server-side code to participate in creating and rendering HTML elements in Razor files.
* Tag Helpers are authored in C#, and they target HTML elements based on element name, attribute name, or parent tag.

https://docs.microsoft.com/en-us/aspnet/core/mvc/views/partial?view=aspnetcore-2.1
Partial views are an effective way to:
1. Break up large markup files into smaller components.
1. Reduce the duplication of common markup content across markup files.
* A partial view is a .cshtml markup file maintained within the Views folder (MVC) or Pages folder (Razor Pages).


