_This page is not targeted at end users, but it is perhaps the first step to moving end users into contributors_

---

The Glimpse team is providing general plugins for ASP.NET and ASP.NET MVC, however it may be beneficial to use additional plugins. Third parties that build frameworks or applications on top of ASP.NET may provide their own plugins to allow an insight in what is happening on the server. 

## Tabs
We recommend to create a new assembly for your plugins and then reference the Glimpse.Core assembly and your business logic assemblies. This way there is no direct dependency of your business logic assemblies on Glimpse.

You need to put your plugin into an assembly, an class in the App_Code folder in a web site project does not work.

### Simple Tab Example
Create a new class library assembly (.NET Framework 4), reference the `Glimpse.Core.dll`. You also need to reference `Glimpse.Core.Extensibility` and `System.Web`, then paste the following code into the `class1.cs`:
```c#
using System.Collections.Generic; 
using Glimpse.Core.Extensibility;

namespace Sample.Docs
{ 
    public class GlimpsePluginSample : TabBase
    { 
        public override string Name
        {
            get { return "Sample"; }
        }

        public override object GetData(ITabContext context)
        {
            var data = new List<object[]> { new[] { "Key", "Value" } };

            data.Add(new object[] { "Hello", "World" });
            data.Add(new object[] { "Hola", "Mundo" });
            data.Add(new object[] { "Hallo", "Welt" });

            return data; 
        }
    }
}
```

All we need to do is implement the `ITab` interface. In this case though, we have implemented `TabBase`, as it takes care of some defaults for us. The `Name` property will be used as the caption of the tab, so make sure you don't create a name that is already there.

The meat of the class is in GetData, this is called by the Glimpse framework and the data it returns is serialized as JSON according to the Glimpse protocol and is then sent to the browser.

To be super flexible we return a generic List of object arrays. The very first object array holds the headers. In our case: `Key` and `Value`. We then just add a few more object arrays with data which translate into rows under our Sample tab.

### More Tab Examples

In many cases you need to display nested data on your tab where the value is not just a string but another set of data.

[[More details...|More Plugin Examples]]

### Tab Extensions
Once you have competed your plugin, there are extra features which you might want to take advantage of. You can take advantage of these features as needed and take the form of a number of different interfaces. These provide functions like, links in the UI that reference Documentation for the plugin, controlling how the layout of the plugin renders, etc.

[[More details...|Plugin Extensions]]

### Ideas
If you are using your own application framework, you may want to write a Glimpse plugin for that. Examples would be:

* **Current User Plugin**: Information about the currently logged on user with information about the permissions or roles the user has or site customization settings of the user.
* **Caching Plugin**: If you run your own caching framework, you may want some metrics on how well the cache works.
* **Complex data structures**: A site uses a complex data structure that drives certain aspects of the site that changes during runtime. A plugin could visualize the structure and the content of the data during the time of the request.
* **Settings**: In addition to app settings you site may use additional settings stored in the database or another configuration store. A plugin could display these settings.
* **Data Access Layer**: There may be Glimpse plugins for Entity Framework or nHibernate in the future, but if you have your own data access layer, you could write a plugin to show all hits to the database. This is especially helpful in cases where you can't use SQL Profiler.

## Replacing Infrastructure
Glimpse allows for various providers that the platform depends on to be replaced. To take advantage of this functionality, the system allows you to register a service locator that will be used by the platform. Once implemented, as an example, you could replace the default logger, with one of your own in order to unify logging across your system.

[[More details...|Replacing Infrastructure]]