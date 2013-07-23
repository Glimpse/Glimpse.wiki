To install Glimpse, just add a DLL reference and make a few changes to `web.config`.

Install Glimpse on each project you want to use it on, not once per server. The quickest way to get Glimpse up and running is by using one of the NuGet packages, but you can also install Glimpse manually.

##Prerequisites

- ASP.NET applications using .NET 3.5 runtime or later, including ASP.NET Webforms and ASP.NET MVC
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

To install Glimpse manually, build the binaries, then update your web application’s `web.config` file.

###Building Glimpse

1. Download the latest `.zip` of the source code from GitHub.
2. Extract the `.zip` file.
3. From a command prompt, browse to the root of the extracted files and execute the command `psake pack`.
4. In Windows Explorer, browse to `{extracted root}/builds/local` and locate `Glimpse.zip`. This file contains the assemblies required to build Glimpse.

Alternatively, you can get the Glimpse assemblies from the Glimpse NuGet Package.

###Configuring Glimpse
If you installed Glimpse manually, you’ll need to update `web.config` with the minimal configuration yourself. This involves adding a custom `<section>` and registering a HTTP module and HTTP handler.

See [Configuration](Configuration) for details of how you can change the configuration from the minimal configuration.

### Custom section

Add a custom `<section>` named `glimpse` to `web.config`:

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