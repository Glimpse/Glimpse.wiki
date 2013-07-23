To install Glimpse, just add a DLL reference and make a few changes to `web.config`.

Install Glimpse on each project you want to use it on, not once per server. The quickest way to get Glimpse up and running is by using one of the NuGet packages, but you can also install Glimpse manually.

##Prerequisites

- ASP.NET applications using .NET 3.5 runtime or later, including ASP.NET Webforms and ASP.NET MVC
- IIS 6+, IIS Express and Visual Studio's Web Development Server

##Installing with NuGet
NuGet is a .NET package manager for Visual Studio 2010, 2012 and 2013. You can download the NuGet Visual Studio extension on the [NuGet CodePlex site](http://nuget.codeplex.com/). For more information, see the [NuGet docs](http://docs.nuget.org/)

Installing Glimpse with NuGet automatically updates 'web.config' to the minimal configuration. [Additional configuration](Configuration) explains how to change the configuration to suit your needs.

###Installing with the Manage NuGet Packages interface

In Visual Studio, in the Solution Explorer, right-click on your web project and select Manage NuGet Packages. Select the Online tab and search _Glimpse_ in the search bar. 

![NuGet Package Manager Interface](//raw.github.com/wiki/Glimpse/Glimpse/images/manageNuGetPackages.png)

For an ASP.NET Webforms project, select the Glimpse ASP.NET package and click Install.

For an ASP.NET MVC project, select Glimpse Mvc3 or Mvc4 and click Install.

Note: the Glimpse Core ('Glimpse') package is not intended for direct use in a web project; it just contains extensibility interfaces.

###Installing with the Package Manager Console

In Visual Studio, open the View menu and select Other Windows -> Package Manager Console. Make sure the Default project is set to your web project.

For an ASP.NET Webforms project, enter 'Install-Package Glimpse.AspNet'.

For an ASP.NET MVC project, enter 'Install-Package Glimpse.Mvc3' or 'Install-Package Glimpse.Mvc4'.

Note: the Glimpse Core ('Glimpse') package is not intended for direct use in a web project; it just contains extensibility interfaces.

##Installing manually

To install Glimpse manually, build the binaries, then update 'web.config'.

###Building Glimpse

1. Download the latest '.zip' of the source code from GitHub.
2. Extract the '.zip' file.
3. From a command prompt, browse to the root of the extracted files and execute the command 'psake pack'.
4. In Windows Explorer, browse to '{extracted root}/builds/local' and locate 'Glimpse.zip'. This file contains the assemblies required to build Glimpse.

Alternatively, you can get the Glimpse assemblies from the Glimpse NuGet Package

###Configuring Glimpse
Glimpse is configured with a custom section called '<glimpse>' in your web application’s 'web.config' file. Installating via NuGet automatically updates 'web.config' with the minimal configuration. If you installed Glimpse manually, you’ll need to update web.config with the minimal configuration yourself.
