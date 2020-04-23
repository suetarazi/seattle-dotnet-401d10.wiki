https://docs.microsoft.com/en-us/aspnet/core/security/authorization/policies?view=aspnetcore-2.1

* An authorization policy consists of one or more requirements. It's registered as part of the authorization service configuration, in the Startup.ConfigureServices method
* Policies are applied to controllers or Razor Pages by using the [Authorize] attribute with the policy name
* An authorization requirement is a collection of data parameters that a policy can use to evaluate the current user principal.
* An authorization handler evaluates the requirements against a provided AuthorizationHandlerContext to determine if access is allowed.
* A handler should return: 
1. A handler indicates success by calling context.Succeed(IAuthorizationRequirement requirement), passing the requirement that has been successfully validated.

1. A handler doesn't need to handle failures generally, as other handlers for the same requirement may succeed.

1. To guarantee failure, even if other requirement handlers succeed, call context.Fail.
