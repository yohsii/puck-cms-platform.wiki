there are two projects, `core` which is a class library and `puckweb` which is an Asp.net MVC 5 project. the `puckweb` project is based on the default mvc 5 web application project with logins using Identity.

because it's based off of the default project template, it contains controllers such as `AccountController` and `ManageController` and associated views which you may not need. feel free to remove these files if you don't need them, it'll help clean up your website.

if you plan on using Entity Framework and Identity, it's recommended that you create a new DbContext rather than modifying the `PuckContext` and it's also recommended that you setup your own `ApplicationUser` (modify the one found in `puckweb/Models/IdentityModels.cs`) and also setup your own `ApplicationUserManager`, `ApplicationSignInManager` and `ApplicationRoleManager`, which can all be found in `puckweb/App_Start/IdentityConfig.cs`.

note that by default, the AccountController uses `PuckSignInManager` and `PuckUserManager` but these can be swapped out for your own `ApplicationSignInManager` and `ApplicationUserManager`.