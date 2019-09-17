let's say you have a section of your website you want to protect behind a login, and the path for that section is `/news/`. 
first create a controller that inherits from `puck.core.Controllers.BaseController` which will have an action named "Protected":

```
public class ProtectedController : BaseController
    {
        [Authorize(Roles = "premium")]
        public ActionResult Protected() {
            return base.Puck();
        }
    }
```
the name of the controller or the action aren't important and can change, you just need a controller that inherits from `puck.core.Controllers.BaseController` with an Action that has an `[Authorize]` attribute that returns `base.Puck()`.

next you need to add a new route to `/app_start/RouteConfig.cs` (add it to the top of the list of routes):
```
routes.MapRoute(
    name: "news",
    url: "news/{*path}"
        , defaults: new { controller = "Protected", action = "Protected", id = UrlParameter.Optional }
    );
```
the route will match anything in your news section and route it to your new controller where authorization takes place and if successful, `base.Puck()` will be executed to retrieve the current page. if unsuccessful, they'll obviously be redirected to the login page.