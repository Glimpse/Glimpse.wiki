# Installation
Glimpse must be installed on a per-project basis, not once per server. The quickest way to get Glimpse up and running is by leveraging one of the NuGet packages, but you can also install Glimpse manually if required.

## Using NuGet
NuGet is a .NET package manager available for Visual Studio 2010 and Visual Studio 2012. For more information and instructions on how to install the NuGet Visual Studio extension, visit the [NuGet CodePlex site](http://nuget.codeplex.com/).

Once NuGet has been installed, you can add a package to your project using either the "Manage NuGet Packages" interface or the "Package Manager Console".

### Manage NuGet Packages Interface

In Visual Studio, open the Manage NuGet Packaged interface: in Solution Explorer, right click on your web project `Manage NuGet Packages -> Online -> Search`. Type "Glimpse" into the search bar.

![NuGet Package Manager Interface](//raw.github.com/wiki/Glimpse/Glimpse/images/manageNuGetPackages.png)

If you have an ASP.NET WebForms project, press the `Install` button on the `Glimpse.AspNet` package. For ASP.NET MVC projects, press `Install` on either the `Glimpse.Mvc3` or `Glimpse.Mvc2` package.

### Package Manager Console

In Visual Studio, open the NuGet console: `View -> Other Windows -> Package Manager Console`. Ensure that the "Default project" is set to your web project.

If you have an ASP.NET WebForms project, type: `Install-Package Glimpse.AspNet`

Or, for an ASP.NET MVC project, type: `Install-Package Glimpse.Mvc3` or `Install-Package Glimpse.Mvc2` depending on the version of ASP.NET MVC you are using.

## Manual Installation

If for some reason you can't use NuGet, you can still manually install Glimpse into your web project. Instructions are provided on the [manual install page](Manual-install).




---

---

---










The package manager will copy new DLLs into your bin directory, make changes to your web.config file and will add a readme file to the `App_Readme` folder.

Glimpse must be installed on a per-project basis, not per server. It does not make any changes outside of your project or web site directory. It can be installed easily via Nuget or manually by referencing the relevant DLLs. To get up and running your simply need to:

1. Install the Glimpse server components.
2. Enable Glimpse for your site on the server.
3. Turn on Glimpse in the browser by setting a cookie.
4. Click on the Glimpse logo in the bottom right hand corner of your page.

## Software Requirements
Glimpse currently only supports Microsoft's ASP.NET 4, both the Web Forms and MVC variety.

So you need:

* Microsoft IIS6 or higher with ASP.NET 3.5 installed
* For MVC projects, you need MVC 3 installed.

As a side note:

* We have not yet tested Mono or IIS 5.1 on Windows XP.
* In the future we plan to support other platforms and web frameworks.



### Deploying Glimpse
Glimpse follows the xcopy deployment approach; all you need to do is copy the Glimpse DLL(s) in the bin directory and the changes in your `web.config`.

## Configure Glimpse on the server
If you installed Glimpse with NuGet you are already good to go, the default settings are meant for local development.

You can manually configure Glimpse in the web.config file. First we have to tell the ASP.NET configuration system that we have a Glimpse section in `web.config`. This is done by adding a node to the in the `configSections` at the very top of the file:
```xml
<configuration>
  <configSections>
    <section name="glimpse" type="Glimpse.Core.Configuration.GlimpseConfiguration" />
  </configSections>
  ...
</configuration>
```

All the 'real' Glimpse configuration then happens in the node 'Glimpse' which can be anywhere under the root configuration node. By default there is only one setting which turns on Glimpse:
```xml
<glimpse defaultRuntimePolicy="On" />
```

You can turn off Glimpse by setting `enable="false"`. By default Glimpse only works for requests that come from the local machine. To change this and find out about more advanced settings, please check the Configuration section in the Reference part.

## Enable Glimpse on the client
Glimpse only kicks into life when it finds an http cookie `glimpsePolicy` with the value 'on' in the request from the browser. There are several ways to get this cookie:

* Browse to `http://yoursite/glimpse.axd` and click on the 'Turn Glimpse On' button.
* If your browser supports bookmarklets you can create one to turn Glimpse on. In Firefox just drag the button onto your bookmarks toolbar or choose 'bookmark this link' in the context menu. In IE9 select the button and choose 'Add to favorites' from the context menu.
* You can manually set the cookie within your site by your own logic based on you own debug settings.

If you get a "Page not found" when browsing to `/glimpse.axd` check the troubleshooting section in the FAQ.

## Using Glimpse on the client
After you have turned on Glimpse for the site by setting the cookie, you should see a small eye icon in the lower right hand corner of any dynamic page of your site. Clicking on the icon brings up the Glimpse panel with various tabs. At this point you can browse through all the data presented to you and get a good idea of how this can be helpful to your development process.

Each tab is described in the reference section and you should have a look there to learn about the more advanced data providers.