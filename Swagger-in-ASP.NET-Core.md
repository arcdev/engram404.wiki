originally posted 2018-11-09 at https://engram404.net/swagger-in-asp-net-core/

I swear every time I start up a new ASP.NET Core API project and try to follow the [Get started with Swashbuckle and ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-2.1&tabs=visual-studio), _something_ seems to go wrong. So here's my take on it…

First, add the NuGet Package
----------------------------
```cs
[Swashbuckle.AspNetCore](https://www.nuget.org/packages/swashbuckle.aspnetcore/)
```
Next, add the using statement
-----------------------------
```cs
using Swashbuckle.AspNetCore.Swagger;
```
Configure the Middleware to generate the swagger doc
----------------------------------------------------
```cs
public void ConfigureServices(IServiceCollection services)
{
	services.AddMvc();

	// after AddMvc
	services.AddSwaggerGen(c => c.SwaggerDoc("v1", new Info
	{
		Title = "TvSauce API", 
		Version = "v1"
	}));
}
```
Enable **static files** the middleware and the UI
-------------------------------------------------
```cs
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
	app.UseStaticFiles();
	app.UseSwagger();

	// Enable middleware to serve swagger-ui (HTML, JS, CSS, etc.), 
	// specifying the Swagger JSON endpoint.
	app.UseSwaggerUI(c => { c.SwaggerEndpoint("/swagger/v1/swagger.json", "My API V1"); });

	app.UseMvc();
}
```
Finally, try it out
-------------------

Start the app and navigate to `/swagger`

In the future...
--------------

I love the fact that the Swagger UI allows us to invoke the various exposed endpoints, but I _hate_ the fact that I have to click on both the **method** and the **Try it out** button.  
At some point, I'll work on the static elements necessary to essentially _always_ make it seem like you clicked on **Try it out**.
