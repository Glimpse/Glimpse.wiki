_This page contains wrong information, but should be cleaned up and reused. In general info seems to be replicated across pages which is bad for maintainability_

---

If for whatever reason you're unable to use NuGet through Visual Studio to install Glimpse, you can set it up manually. Alternatively you could use the NuGet command line tool, which is downloadable from the [NuGet Codeplex Site](http://nuget.codeplex.com/).

## Changing your web.config file

To activate Glimpse, you have to make changes to your web.config:

The Glimpse configuration has to be registered with the ASP.NET configuration system. This is done by adding a node in the `configSections` at the very top of the file:

```xml
<configuration>
  <configSections>
    <section name="glimpse" type="Glimpse.Core.Configuration.GlimpseConfiguration" />
  </configSections>
  ...
</configuration>
```

Add the main Glimpse configuration section anywhere within `<configuration>` to enable Glimpse:

`<glimpse enabled="true" />`

Finally you have to plug in Glimpse into the ASP.NET request pipeline. We are using both a http handler and an http module to do this:

**Using a site on IIS6, in IIS7.x classic pipeline mode or Visual Studio Development Server**

For this scenario you need to add the handler and the module in the <system.web> section of your web.config file:

```xml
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

Here the settings have to go into the `<system.webServer>` section:

```xml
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

```xml
<system.webServer>
   <validation validateIntegratedModeConfiguration="false"/>
   ...
</system.webServer>
```

For more information about options in the web.config file, see the [[configuration page|Configuration]].