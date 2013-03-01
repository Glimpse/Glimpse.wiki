_This file contains chunks of text from before the wiki cleanup_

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



---

---

---


## Using Glimpse on the client
After you have turned on Glimpse for the site by setting the cookie, you should see a small eye icon in the lower right hand corner of any dynamic page of your site. Clicking on the icon brings up the Glimpse panel with various tabs. At this point you can browse through all the data presented to you and get a good idea of how this can be helpful to your development process.

Each tab is described in the reference section and you should have a look there to learn about the more advanced data providers.



---

---

---


_Serves as a landing page, but may be a little too wide ATM_

---

Glimpse allows you to take a never before seen look inside your server. Instead of forcing you to go line by line inside your code, Glimpse does the work for you. It tells you exactly what's going on with each web request. It's able to summarize your server data in a way that facilitates ease of understanding. Glimpse is the tool that not only lets you follow your code, it combines and displays your data in such a way that the debugging process that once took hours can now take minutes. 

## [About](About)
In the simplest terms, what Firebug does for client-side debugging, Glimpse does for server-side debugging. It provides the best view into the inner workings of your application while remaining incredibly easy to install, configure and use. Glimpse allows you to view your application's configuration settings, database connection strings, request diagnostics and the server environment details themselves.

* Debug faster: See what your server is really doing under the hood
* Be more productive: Stop setting endless breakpoints trying to catch a problem
* Just works: Once its included, Glimpse just works and doesn't get in your way
* Rich array of plugins: Whether its ASP.NET or MVC, there is probably a plugin for what you want

[More details...](About)

## [Getting Started](Getting-started)
Glimpse has to be added on a per-site basis, not once per server. It does not make any changes outside of your project or web site directory. It can be installed easily via Nuget or manually by referencing the relevant DLLs. To get up and running your simply need to:

1. Install the Glimpse server components.
2. Enable Glimpse for your site on the server.
3. Turn on Glimpse in the browser by setting a cookie.
4. Click on the Glimpse logo in the bottom right hand corner of your page.

[More details...](Getting-started)

## [Plugins/Tabs](Default-Tabs)
Each server plugin corresponds to a tab on the client and a data provider on the server. The data on a tab is displayed in a tabular way. In many cases the data has nested sections where one cell is actually another table. Depending on the size of the nested data we display the table right away or just show the beginning of the underlining JSON and you need to 

[More details...](Default-Tabs)

## [Extending](Extending)
The Glimpse team is providing general plugins for ASP.NET and ASP.NET MVC, however it may be beneficial to use additional plugins. Third parties that build frameworks or applications on top of ASP.NET may provide their own plugins to allow an insight in what is happening on the server. 

[More details...](Extending)

## [Contributing](Contributing)
Glimpse was only made possible by the support and dedication of the community. If you would like to contribute to Marionette's source code, please read the [guidelines](Contributing) for pull requests and contributions. Following these guidelines will help make your contributions easier to bring in to the next release.

[More details...](Contributing)

## [Specification](Specification)
The Glimpse Protocol is what makes Glimpse unique. It may appear to be complicated but in reality it's only a JavaScript object that is interpreted and rendered. The interpretation that occurs simply makes certain assumptions about how data that is structured a particular way should be formatted. In addition to the protocol, there are a variety of endpoints that the server provides and client utilizes to provide extended functionality (i.e. ajax detection, historical requests, etc).

[More details...](Specification)