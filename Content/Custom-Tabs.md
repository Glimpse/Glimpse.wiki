# Custom Tab #

Tabs are used in the Glimpse client to logically separate diagnostics data and provide for extensibility.

## Tab Examples ##

The Glimpse team ships tabs useful for ASP.NET WebForms and ASP.NET MVC development which are all available on [GitHub](https://github.com/glimpse/glimpse).

The following is a simple sample tab which lists out all configured HTTP Modules for a given web application:

	using System.Collections.Generic;
	using Glimpse.AspNet.Extensibility;
	using Glimpse.AspNet.Extensions;
	using Glimpse.Core.Extensibility;

	namespace Glimpse.Tab.Sample
	{
		public class Modules : AspNetTab
		{
			public override object GetData(ITabContext context)
			{
				var result = new List<string[]> { new[] { "Order", "Name", "Type" } };
				var count = 0;

				var httpContext = context.GetHttpContext();

				foreach (var key in httpContext.ApplicationInstance.Modules.AllKeys)
				{
					result.Add(new[] { count++.ToString(), key, httpContext.ApplicationInstance.Modules[key].GetType().FullName });
				}

				return result;
			}

			public override string Name
			{
				get { return "Module"; }
			}
		}
	}

## Custom Tab ##

Glimpse tabs are implementations of the `ITab` interface, or the `TabBase` or `AspNetTab` abstract base classes. `TabBase` simply selects a few common default configuration options for a tab, and `AspNetTab` does the same for tabs specifically targeting the ASP.NET runtime.

The `Name` property is used as the label of the tab in the Glimpse client and the `GetData` method returns the data to be displayed inside of said tab.

`GetData` may return any arbitrary object (graph) and Glimpse will do its best to render the output in a sensible fashion. If additional control of the rendered output is desired, `Glimpse.Core.Tab.Assist.Plugin` provides a fluent interface for doing just that. Documentation for this namespace can be found on the original contributors ([@kristofferahl](https://github.com/kristofferahl/)) blog:

- [Introduction](http://kristofferahl.tumblr.com/post/31937158341/tab-authoring-in-glimpse-1-part1)
- [Sections, Rows and Columns](http://kristofferahl.tumblr.com/post/31996623630/tab-authoring-in-glimpse-1-part2)
- [Styling Rows and Columns](http://kristofferahl.tumblr.com/post/32042641565/tab-authoring-in-glimpse-1-part3)

## Optional Enhancements ##

Glimpse tabs can be enhanced to provide a better user experience in many different ways. None of the following are required, but are all nice touches.

### Tab Documentation ###

Each tab can provide a contextual help button to its users. 

![Help Button](//raw.github.com/wiki/Glimpse/Glimpse/images/help.png)

The help button is only rendered when the tab also implements the `IDocumentation` interface and provides a `DocumentationUri`.

    public class CustomTab : ITab, IDocumentation
    {
        public string DocumentationUri
        {
            get { return "http://somesite.com/help/customTab"; }
        }

        public string Name
        {
            get { return "Custom Tab"; }
        }

        public object GetData(ITabContext context)
        {
            //return some data
        }
    }

Tab authors can feel free to host their tab's documentation on [getGlimpse.com](http://getGlimpse.com). Simply update the [documentation wiki](https://github.com/Glimpse/Glimpse/wiki/) and ask to for the content to be deployed.