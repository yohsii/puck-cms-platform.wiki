Puck supports multi site and 1:1 approach to multilingual web sites.

## Multi site
for this approach, you have multiple site roots in the back office mapped to different domains. for example, the root level content `HomeUK` might be your default so this can be mapped to `*`, an asterisk mapping sets it as a wildcard meaning it's the default for all domains. then you might have another root named `ContentJP` which you can map to the domain `jp.domain.com`. in the localisation settings for these roots, they will be set to have the variant name of `en-gb` and `ja-jp`, respectively and content queries in your views will respect these settings and retrieve the correct language content.

you can also set different localisation settings further down the site tree so although `HomeUK` might be set to the language variant `en-gb`, `HomeUK/News` could be set to a different language if you prefer.

## 1:1 approach
for this approach, you can simply have translations of all of your content under one site root. if you click the settings icon for a content item in the site tree, you will have the option to translate to one of the available languages you've set in the settings->languages page of the Backoffice.

in your views, you can then [query](https://github.com/yohsii/puck-core/wiki/Querying-for-content) for available translations (called variants) and display a drop down or link to show that translation.

## mixing both approaches
if you wanted to have 1:1 translations but have the current language used by Puck to be mapped by the domain/subdomain or some other custom method, you can pass the language you would like to use to Puck as an override to the default culture setting for that page.

by default, the `HomeController` inherits from Pucks `BaseController` and calls `base.Puck()` in the `Index` action to serve the current page. 

in this approach, you could check what the subdomain is of the current request, for example `en-gb.domain.com` and use that to pass the language to Puck. so you'd pass it like so:
```cs
public IActionResult Index()
{
     var variantFromSubdomain = Request.Host.Host.Split(".")[0];
     return base.Puck(variant:variantFromSubdomain);
}
```
likewise you could get the culture/variant from the querystring:
```cs
public IActionResult Index(string variantFromQuerystring=null)
{
     return base.Puck(variant:variantFromQuerystring);
}
```
here the variant will be taken from the querystring if it exists, if null the current culture setting for that node will be used by default.

in your views when using `QueryHelper` to [query](https://github.com/yohsii/puck-core/wiki/Querying-for-content) for content, you would then use the `CurrentLanguage()` method of `QueryHelper` to make sure that the content returned is of the current language.