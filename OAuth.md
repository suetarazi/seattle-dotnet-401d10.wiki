https://docs.microsoft.com/en-us/aspnet/core/security/authentication/social/?view=aspnetcore-2.1&tabs=visual-studio

* Article that explains how to use external authentication (via Facebook, Google, etc)
1. Under Authentication, select Change and set the authentication to Individual User Accounts. Select OK.
1. In the Create a new ASP.NET Core Web Application window, select Create.
1. Apply Migrations
1. Forward request information with a proxy or load balancer
1. Use SecretManager to store tokens assigned by login providers
1. Setup login providers required by your application

https://www.jerriepelser.com/blog/authenticate-oauth-aspnet-core-2/
* An example of registering an OAuth app with GitHub
* The steps involved:
1. The Consumer makes a request to the Service Provider authorization endpoint to authorize the user.
1. The Service Provider authenticates the user and prompts them whether to authorize the Consumer to access their information.
1. If the user authorizes the Consumer, the Service Provider redirects back to the redirect URI on the Consumer’s website with a temporary access code.
1. The Consumer calls the token endpoint on the Service Provider website to exchange the code for a more permanent access token.
1. The Service Provider grants an access token which can be used to authenticate subsequent requests to protected resources
![diagram](https://www.jerriepelser.com/static/1bbb72105e640cd3502b28d932e62f06/1ee5b/oauth-flow.png)
