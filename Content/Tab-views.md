_Just a lite scrubing. Ensure consistency_

---

The Views tab shows all calls made to configured View Engine(s) and View(s).

## Layout

[Image - View tab screenshot]

1. **Ordinal**: As views are evaluated in sequence, this lets you see the order that MVC is finding views
1. **Requested View**: Name of view that is trying to be resolved
1. **Master Override**:
1. **Partial**: Whether it's a partial view that is trying to be resolved
1. **View Engine**: Which view engine is being asked to resolve the view
1. **Check Cache**: Whether it's trying to resolve the view from the cache
1. **Found**: Whether a view match was found
1. **Details**: The details of the match that tried to occur. In the case where a match failed it will show where it checked for matches. In a successful match, it will show the data passed to that view.

## Did you know

* **Unused View Engines:** Most people don't know that by default, with the advent of MVC3, there are actually two view engines registered by default (WebFormViewEngine and RazorViewEngine). In most cases, site only actively uses one of these engines.

 In the example shown, we can see that the RazorViewEngine is extensively being used, whereas WebFormViewEngine isn't be used. Knowing that in our site we only use RazorViewEngine, we can remove the WebFormViewEngine.

 Once done we are actively reducing the number of lookups that are being performed. Here is how you would remove unused view engines:

```
public class Global : HttpApplication
{
    public void Application_Start()
    {
        // Clears all previously registered view engines.
        ViewEngines.Engines.Clear();

        // Registers the Razor view engine.
        ViewEngines.Engines.Add(new RazorViewEngine());
    }
}
```

 or in VB:

```
Public Class MvcApplication
    Inherits System.Web.HttpApplication

    Sub Application_Start()
        ViewEngines.Engines.Clear()
        ViewEngines.Engines.Add(New RazorViewEngine)
    End Sub
End Class
```

 Different types of data passed to the view: As of ASP.NET MVC3 there are three different ways the controller can pass data to the view: ViewData, TempData and Model. Glimpse shows you the data that is passed to all three of these so that you can compare the data being passed in vs. the data being rendered.

 If you are using DisplayFor/EditorFor, this information can also be used in conjunction this the Metadata tab to determine why data on a page may not be rendering as expected. 

## Frequently Asked Questions

* **What are the rows highlighted in yellow and why am I seeing more than one?**

  These rows show you successful matches that a View Engine has made. Depending on your scenario you may have many matches as the View Engines may be searched not only to resolve the core view, but also any Partial Views that the page (or Layout / Master Page reference) and/or any DisplayFor/EdititorFor.

* **Why are you showing me non matches (i.e. rows that aren't yellow)?**

 As this tab is trying to show you how MVC is searching View Egines within your site, its important to show the non matches that are made. This helps you make decisions as to whether any optimizations can be made in this area (i.e. removing unused View Engines) or where something is not behaving as exspected.

* **I don't want all of my View Model's properties to be serialized, how to I suppress properties being serialized?**

  You may want to do this for any number of reasons. For instance, if you are sending your data models to the view and your data models lazy load from a database (as your can do with Entity Framework or other ORMs), Glimpse will trigger these properties to load. To avoid this from happening, you can either annotate properties that you don't want serialized with a [ScriptIgnore] attribute, or you can implement an IGlimpseConverter. IGlimpseConverters allow for explicit control over how an object is serialized. In the following example a System.Web.Configuration.CustomErrorsSection object has man of its properties removed before serialization:

```
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Web.Configuration;
    using Glimpse.Core.Extensibility;

    namespace Glimpse.Core.Converter
    {
        [GlimpseConverter]
        internal class CustomErrorsSectionConverter:IGlimpseConverter
        {
            public IDictionary<string, object> Serialize(object obj)
            {
                var source = obj as CustomErrorsSection;
                if (source == null) return null;

                var errors = source.Errors.Cast().ToDictionary(error => error.StatusCode.ToString(), error => error.Redirect);

                var result = new Dictionary<string, object>
                                 {
                                     {"Mode", source.Mode.ToString()},
                                     {"RedirectMode", source.RedirectMode.ToString()},
                                     {"DefaultRedirect", source.DefaultRedirect},
                                     {"Errors", errors.Count > 0 ? errors : null },
                                 };

                return result;
            }

            public IEnumerable SupportedTypes
            {
                get
                {
                    yield return typeof(CustomErrorsSection);
                    yield break;
                }
            }
        }
    }
```
