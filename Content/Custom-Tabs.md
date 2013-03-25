# Custom Tab

Tabs are used in the Glimpse client to logically separate diagnostics data and provide for extensibility.

## Tab Examples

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

## Custom Runtime Tab

Glimpse tabs are implementations of the `ITab` interface, or the `TabBase` or `AspNetTab` base classes. `TabBase` simply selects a few common default configuration options for a tab, and `AspNetTab` does the same for tabs specifically targeting the ASP.NET runtime.

The `Name` property is used as the label of the tab in the Glimpse client and the `GetData` method returns the data to be display inside of said tab.