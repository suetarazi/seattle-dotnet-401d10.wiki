https://docs.microsoft.com/en-us/aspnet/core/security/authorization/claims?view=aspnetcore-2.1
*  Claims based authorization, at its simplest, checks the value of a claim and allows access to a resource based upon that value.
Adding a claims check:
1. First you need to build and register the policy. This takes place as part of the Authorization service configuration, which normally takes part in ConfigureServices() in your Startup.cs file.
1. then apply the policy using the Policy property on the AuthorizeAttribute attribute to specify the policy name
1. You can specify a list of allowed values when creating the policy. 

https://andrewlock.net/introduction-to-authentication-with-asp-net-core/
* Authentication is the process of determining who you are
* Authorization = permissions


https://digitalmccullough.com/posts/aspnetcore-auth-system-demystified.html
* Claims are named value pairs, or facts about a user
* Are statements about who the idenity is; not what they can do
* used for security purposes

* Identity - contains claims
* ex. passport, driver's license

* Principle is the user itself

* Principle -> has many identities -> identities have many claims


