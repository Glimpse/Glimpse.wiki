_The info on this page is all against the old version. Unpdate_

---

On the server all configuration happens in the glimpse section of your web.config. When installing Glimpse using NuGet only a minimal configuration is set. There are defaults for all the optional settings which are described here. 

## ConfigSections

The Glimpse configuration has to be registered with the ASP.NET configuration system. This is done by adding a node in the `configSections` at the very top of the file:

```
<configuration>
  <configSections>
    <section name="glimpse" type="Glimpse.Core.Configuration.GlimpseConfiguration" />
  </configSections>
  ...
</configuration>
```

## Root

The minimum configuration you need to get Glimpse working is as follows.

`<glimpse enabled="true" />`

All settings for Glimpse are within a Glimpse node under <configuration> The Glimpse node itself can have optional attributes:

```
<glimpse 
    enabled="false" 
    requestLimit="15" 
    loggingEnabled="false" 
    cacheEnabled="true" 
    ipForwardingEnabled="false" >
    ...
</glimpse>
```

* **enabled**: is a boolean with a default value of "false". It allows us to turn off Glimpse completely.
* **requestLimit**: is an integer with a default value of 15. Glimpse "remembers" the debug information for a number of requests on the server. This is important for the Ajax and Remote tabs to work. This number defines how many requests are stored.
* **loggingEnabled**: another boolean with a default value of "false". This is used for internal debugging only and should not be changed.
* **cacheEnabled**: boolean with a default of "true". By default the Glimpse resources such as the JavaScript and the images are cached by the browser. You can disable this caching by changing this setting to "false".
* **ipForwardingEnabled**: boolean with a default of "false". If you enable this, the IP address check (see below) will support cases where the server is behind a proxy/load balancer.

The following sections are all sub-sections of the main Glimpse section.
## IP addresses

Our first section enables the IP address filtering:

```
<ipAddresses>
    <add address="127.0.0.1" />
    <!--IPv4-->
    <add address="::1" />
    <!--IPv6-->
</ipAddresses>
```

Shown here are the defaults, meaning Glimpse only accepts requests from the local machine. If the browser is on a different machine from the server, the Glimpse server component will ignore the Glimpse cookie and will not send any data to the browser.

If you want to use Glimpse in a remote browser you need to add the IP address of that machine. This is straightforward when you are only using IPv4, however on Vista and Windows 7 you may be on IPv6 only. Use "ipconfig" in cmd.exe to find out the IPv6 address of the machine with the browser and then add it to the allowed addresses:

```
<ipAddresses>
    <add address="127.0.0.1" />
    <add address="192.168.100.59" />
    <add address="::1" />
    <add address="fe80::f17e:d177:359f:6cee%14" />
</ipAddresses>
```

## Blacklist for plugins

The next section is the blacklist for plugins, the default is empty:

`<pluginBlacklist/>`

Which means we don't blacklist any plugins and all available plugins send data down to the browser. You can remove certain plugins by adding them to the section like this:

```
<pluginBlacklist>
      <add plugin="Glimpse.Mvc3.Plugin.MetaData" />
      <add plugin="Glimpse.Mvc3.Plugin.Binders" />
      <add plugin="Foo.Bar.GlimpsPlugins.CurrentUser" />
</pluginBlacklist>
```

The string in the plugin attribute must be the class name of the plugin including the full namespace.

Why would you want to do this? Maybe there is a plugin that you never use and it just fills up the space in the tab bar. Or when in a production environment there are certain plugins that reveal too much information to a user. Other reasons may be that one of you own plugins is not stable, or that a plugin can cause performance issues in certain cases.

To see a list of the plugins that you can blacklist, simply go to your /Glimpse.axd page. This shows a list of all plugins that Glimpse has detected (both official Glimpse Plugins and 3rd Party plugins) and which ones are currently disabled (if you have disabled any).
Blacklist for URLs

Another optional blacklist, this is for Urls. It allows you to disable Glimpse for certain pages on your site. There are several use cases for this feature:

*     You may have static html files on your site, if you have set 'runAllManagedModulesForAllRequests' to true in web.config, these files are processed by the ASP.NET runtime and the Glimpse data is appended to them. This usually doesn't make any sense because it is not very helpful for static files. So you can add a blacklist entry for '\.html?$' for exclude such files.
*     You are using frames on your site. You want Glimpse for your main content frame but not for the navigation frames because they are pretty static and also too small to display the Glimpse panel. Luckily the pages displaying the navigation always have the same name, so you can add a blacklist entry like 'topmenu\.aspx'.
*     You are using a control that makes Ajax requests, but does not use the 'XMLHttpRequest' http header. By adding debug information to this request, Glimpse is breaking that control. You can add a blacklist entry to disable Glimpse for such cases: 'somecontrol[\d]+\.asdx$'

```
<urlBlacklist>
    <add url="\.html?$"/>
    <add url="topframe\.aspx" />
    <add url="navigation" />
</urlBlacklist>
```

Within the urlBlacklist node you can add your entries. The url attribute takes a regular expression to be matched against the url of the request. If any of your entries matches the url, Glimpse is not executed for the request.

## Content Types

Next up are the content types, the default is:

```
<contentTypes>
    <add contentType="text/html" />
    <add contentType="application/json" />
</contentTypes>
```

This means Glimpse is only attaching its data to responses with a content type or text/html and application/json which is the majority of web pages.

Note, for ajax requests a Glimpse identifier is added to the http response headers and the Glimpse data is then later retrieved. This is intended so that Glimpse doesn't affect the data in your Ajax response.
Environments

Finally we have environments, again the default is empty:

`<environments/>`

But you may want something like this:

```
<environments>
      <add name="Dev" authority="localhost:33333" />
      <add name="Test" authority="test.getglimpse.com" />
      <add name="Prod" authority="getglimpse.com" />
</environments>
```

Defining your environments like this allows glimpse to show you what environment you are currently in and allows you to switch to another one of the defined environments using the current context. At the moment this context only extends to the URL but it makes trying to compare environments when you notice something out of the ordinary much easier than it might be normally.
Handler and Module configuration

Glimpse uses an http handler and an http module to do its magic. If you've install Glimpse via NuGet all the required changes to your web.config are made for you. If you've installed Glimpse manually here's what you need to change.

Using a site on IIS6, in IIS7.x classic pipeline mode or Visual Studio Development Server
For this scenario you need to add the handler and the module in the <system.web> section of your web.config file:

```
<system.web>
   <httpModules>
       <add name="Glimpse" type="Glimpse.Core.Module,Glimpse.Core"/>
   </httpModules>
   <httpHandlers>
       <add path="glimpse.axd" verb="GET,POST" type="Glimpse.Core.Handler,Glimpse.Core"/>
   </httpHandlers>
    ...
</system.web>
```

**For IIS 7.x in integrated pipeline mode and IIS Express**

Here the settings have to go into the <system.webServer> section:

```
<system.webServer>
   <modules>
       <add name="Glimpse" type="Glimpse.Core.Module,Glimpse.Core" preCondition="integratedMode"/>
   </modules>
   <handlers>
       <add name="Glimpse" path="glimpse.axd" verb="GET,POST" type="Glimpse.Core.Handler,Glimpse.Core" 
          preCondition="integratedMode" />
   </handlers>
   ...
</system.webServer>
```

If you are switching between the two server options you can have the settings in both places but need to add the following to the <system.webServer> section:

```
<system.webServer>
   <validation validateIntegratedModeConfiguration="false"/>
   ...
</system.webServer>
```