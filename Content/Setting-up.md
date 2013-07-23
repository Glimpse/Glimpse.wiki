To get Glimpse up and running, you need to:
- Install Glimpse, either [using NuGet](Setting-up#installing-with-nuget) or [manually](Setting-up#installing-manually)
- [Make configuration changes](Setting-up#configuring-glimpse) to your web application’s `web.config` file
- [Enable Glimpse](Setting-up#enabling-glimpse)

Install Glimpse on each project you want to use it on (rather than once per server). The quickest way to get Glimpse up and running is by using one of the NuGet packages, but you can also install Glimpse manually.

##Prerequisites

- ASP.NET applications using .NET 4.0 runtime or later, including ASP.NET Webforms and ASP.NET MVC
- IIS 6+, IIS Express and Visual Studio's Web Development Server

##Installing with NuGet

NuGet is a .NET package manager for Visual Studio 2010, 2012 and 2013. You can download the NuGet Visual Studio extension on the [NuGet CodePlex site](http://nuget.codeplex.com/). For more information, see the [NuGet docs](http://docs.nuget.org/).

Installing Glimpse with NuGet automatically updates `web.config` with the minimal configuration. See [Configuration](Configuration) for details of how you can change the configuration.

###Installing with the Manage NuGet Packages interface

In Visual Studio, in the Solution Explorer, right-click on your web project and select **Manage NuGet Packages**. Select the Online tab and enter _Glimpse_ in the search bar. 

![NuGet Package Manager Interface](//raw.github.com/wiki/Glimpse/Glimpse/images/manageNuGetPackages.png)

For an ASP.NET Webforms project, select the **Glimpse ASP.NET** package and click **Install**.

For an ASP.NET MVC project, select **Glimpse Mvc3** or **Mvc4** and click **Install**.

Note: the Glimpse Core (`Glimpse`) package is not meant for use in a web project; it contains extensibility interfaces.

###Installing with the Package Manager Console

In Visual Studio, open the **View** menu and select **Other Windows** -> **Package Manager Console**. Make sure your web project is the Default project.

For an ASP.NET Webforms project, enter `Install-Package Glimpse.AspNet`.

For an ASP.NET MVC project, enter `Install-Package Glimpse.Mvc3` or `Install-Package Glimpse.Mvc4`.

Note: the Glimpse Core (`Glimpse`) package is not meant for use in a web project; it contains extensibility interfaces.

##Installing manually

To install Glimpse manually, build the binaries, then update `web.config`.

###Building Glimpse

1. Download the latest `.zip` of the source code from GitHub.
2. Extract the `.zip` file.
3. From a command prompt, browse to the root of the extracted files and execute the command `psake pack`.
4. In Windows Explorer, browse to `{extracted root}/builds/local` and locate `Glimpse.zip`. This file contains the assemblies required to build Glimpse.

Alternatively, you can get the Glimpse assemblies from the Glimpse NuGet Package.

##Configuring Glimpse

If you installed Glimpse using NuGet, `web.config` should have been updated with the minimal configuration automatically, but you may want to check that this has happened correctly.

If you installed Glimpse manually, you’ll need to update `web.config` with the minimal configuration yourself. This involves adding a custom `<section>` and registering a HTTP module and HTTP handler.

See [Configuration](Configuration) for details of how you can change the configuration from the minimal configuration.

### Custom section

Add a custom `<section>` named `glimpse` to the `<configSections>` in `web.config`:

	<configuration>
		<configSections>
			<section name="glimpse" type="Glimpse.Core.Configuration.Section, Glimpse.Core" />
		</configSections>
	</configuration>

### HTTP module and HTTP handler

Register a custom HTTP module and HTTP handler with ASP.NET. The module and handler can be registered in the `<system.web>` section (for older versions of IIS), in `<system.webServer>`, or in both.

For `<system.web>`:

	<system.web>
		<httpModules>
			<add name="Glimpse" type="Glimpse.AspNet.HttpModule, Glimpse.AspNet"/>
		</httpModules>
		<httpHandlers>
			<add path="glimpse.axd" verb="GET" type="Glimpse.AspNet.HttpHandler, Glimpse.AspNet"/>
		</httpHandlers>
	</system.web>

For `<system.webServer>`:

	<system.webServer>
		<modules>
			<add name="Glimpse" type="Glimpse.AspNet.HttpModule, Glimpse.AspNet" preCondition="integratedMode"/>
		</modules>
		<handlers>
			<add name="Glimpse" path="glimpse.axd" verb="GET" type="Glimpse.AspNet.HttpHandler, Glimpse.AspNet"  preCondition="integratedMode" />
		</handlers>
	</system.webServer>

##Enabling Glimpse

You need to enable Glimpse on both the server and the client.

###Enabling Glimpse on the server

If you installed using NuGet, the Glimpse `defaultRuntimePolicy` should have been added to `web.config` automatically. Otherwise, add this to `web.config`:

`<glimpse defaultRuntimePolicy="On" endpointBaseUri="~/Glimpse.axd"/>`

To enable Glimpse, set the `defaultRuntimePolicy` to `On`. To disable Glimpse completely, set it to `Off`. See [Policy management](#Configuration#Policy-management) for other options for the runtime policy.

###Enabling Glimpse on the client

Browse to the `endpointBaseUri`, which defaults to `http://<your-site>/Glimpse.axd`, and click **Turn Glimpse On**. When you go to `http://<your-site>/`, Glimpse should be running in the lower right corner.

You can also turn Glimpse off at the `endpointBaseUri` by clicking **Turn Glimpse Off**.

### Glimpse bookmarklets

You can use the buttons on the `endpointBaseUri` page as [bookmarklets](//en.wikipedia.org/wiki/Bookmarklet) to simplify turning Glimpse on and off.

In Firefox:
* Drag the button onto your bookmarks toolbar
* Right-click the button and select **Bookmark This Link**.

In Chrome:
* Drag the button onto your bookmarks toolbar.

In Internet Explorer 9:
* Drag the button onto your bookmarks toolbar
* Right-click the button and select **Add to favorites**. In the **Create in** drop down, select **Favorites Bar**.
