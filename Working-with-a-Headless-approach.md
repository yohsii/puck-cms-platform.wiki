Puck is pretty flexible, you don't need to use razor views if you don't wan't to. You could instead return JSON of the current page or other queried content.

By default, there is a catch-all endpoint mapped to the `HomeController` `Index` action. The code for this mapping is in `Startup.cs`:
```cs
endpoints.MapControllerRoute(
   name: "default",
   pattern: "{**path}"
   ,defaults: new { controller = "Home", action = "Index"}
);
```
`HomeController` inherits from `puck.core.Controllers.BaseController` and if you look at the `Index` action:
```cs
public IActionResult Index()
{
    return base.Puck();
}
```
all it does is call the inherited Puck action which will get the current page and render a view.
if you wanted to go headless, you could just return the current page as JSON:

```cs
public IActionResult Index()
{
    var currentPage = QueryHelper<BaseModel>.Current();
    return Json(currentPage);
}
```
this is a simple example but in a real world scenario you'll likey want to use the [QueryHelper](https://github.com/yohsii/puck-core/wiki/Querying-for-content) to get multiple pieces of content and compose them into a ViewModel to return to the client. you'll also likely be calling Puck from another app, something like a single page app which contains your views or a mobile app and in this scenario you can set up your Puck project to [allow cross origin requests](https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-3.1). then your single page app hosted on a different domain can make requests to Puck and get the JSON responses.