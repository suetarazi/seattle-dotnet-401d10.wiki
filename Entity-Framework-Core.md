https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-3.1
* Article contains step by step instructions on how to create a .NET app and then add database tables

https://docs.microsoft.com/en-us/ef/core/
* Entity Framework Core can serve as an object-relational mapper (O/RM), enabling .NET developers to work with a database using .NET objects.
* supports many database engines.
* Data access is performed using a model that is made up of entity classes and a context object that represents a session with the database.
* Can then query the database and save data to the database

https://docs.microsoft.com/en-us/aspnet/core/mvc/models/validation?view=aspnetcore-2.1
* Model validation occurs after model binding and reports errors where the data doesn't conform to business rules.
* Model validation must occur before the execution of a controller action or a Razor Pages handler method.
* Several built in validations (from article): 
1. [CreditCard]: Validates that the property has a credit card format.
1. [Compare]: Validates that two properties in a model match. For example, the Register.cshtml.cs file uses [Compare] to validate the two entered passwords match. Scaffold Identity to see the Register code.
1. [EmailAddress]: Validates that the property has an email format.
1. [Phone]: Validates that the property has a telephone number format.
1. [Range]: Validates that the property value falls within a specified range.
1. [RegularExpression]: Validates that the property value matches a specified regular expression.
1. [Required]: Validates that the field is not null. See [Required] attribute for details about this attribute's behavior.
1. [StringLength]: Validates that a string property value doesn't exceed a specified length limit.
1. [Url]: Validates that the property has a URL format.
1. [Remote]: Validates input on the client by calling an action method on the server. See [Remote] attribute for details about this attribute's behavior.
* Can also design your own



