# Installation
Installation of Glimpse is relatively straight forward, requiring just a few DLL references and `web.config` changes.

Glimpse must be installed on a per-project basis, not once per server. The quickest way to get Glimpse up and running is by leveraging one of the NuGet packages, but you can also install Glimpse manually if required.

Glimpse prerequisites:

- ASP.NET applications using .NET 3.5 runtime (or greater) - including ASP.NET Webforms and ASP.NET MVC
- IIS 6+, IIS Express and Visual Studio's Web Development Server

## Using NuGet
NuGet is a .NET package manager available for Visual Studio 2010 and Visual Studio 2012. For more information and instructions on how to install the NuGet Visual Studio extension, visit the [NuGet CodePlex site](http://nuget.codeplex.com/).

Once NuGet has been installed, you can add a package to your project using either the "Manage NuGet Packages" interface or the "Package Manager Console".

### Manage NuGet Packages Interface

In Visual Studio, open the Manage NuGet Packaged interface: in Solution Explorer, right click on your web project `Manage NuGet Packages -> Online -> Search`. Type "Glimpse" into the search bar.

![NuGet Package Manager Interface](//raw.github.com/wiki/Glimpse/Glimpse/images/manageNuGetPackages.png)

If you have an ASP.NET WebForms project, press the `Install` button on the `Glimpse.AspNet` package. For ASP.NET MVC projects, press `Install` on either the `Glimpse.Mvc4`, `Glimpse.Mvc3`, or `Glimpse.Mvc2` package.

*(Note: There is also a package called `Glimpse`, which contains extensibility interfaces and is not intended for direct use in a web project.)*

### Package Manager Console

In Visual Studio, open the NuGet console: `View -> Other Windows -> Package Manager Console`. Ensure that the "Default project" is set to your web project.

If you have an ASP.NET WebForms project, type: `Install-Package Glimpse.AspNet`

Or, for an ASP.NET MVC project, type: `Install-Package Glimpse.Mvc3` or `Install-Package Glimpse.Mvc2` depending on the version of ASP.NET MVC you are using.

*(Note: There is also a package called `Glimpse`, which contains extensibility interfaces and is not intended for direct use in a web project.)*

## Manual Installation

If for some reason you can't use NuGet, you can still manually install Glimpse into your web project. Instructions are provided on the [manual install page](Manual-install).