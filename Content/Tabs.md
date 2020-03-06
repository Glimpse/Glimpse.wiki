The diagnostics information displayed in the Glimpse panel is organised into tabs. Each tab contains data specific to various server side concerns, and comes as part of a NuGet package.

## Concepts 

Tabs are one of two main means (the other being [Heads-up Display](Heads-up-Display)) by which data is transferred from the core of Glimpse to the UI. The tabs that are shown are driven by which packages you have referenced or have [created yourself](Custom-Tabs).

### Make your own

Are you interested in creating your own tabs? It's easy and straight forward.

 - [Creating your own custom tabs](Custom-Tabs)

## Core

These tabs are part of the core `Glimpse` package, and so are always part of a Glimpse installation. They are not specific to any web development framework:

### Tabs

 * [Ajax](Ajax-Tab)
 * [History](History-Tab)
 * [Timeline](Timeline-Tab)
 * [Trace](Trace-Tab)

**Note:** `Ajax` and `History` tabs allow you to change the HTTP request that Glimpse is currently displaying information for. Unlike all the other tabs, they don't display diagnostics information.

### Package

* [Glimpse](http://nuget.org/packages/Glimpse) - `Install-Package Glimpse`

## ASP.NET

The `Glimpse.AspNet` package adds these tabs to Glimpse, which can be used for diagnosing problems common to ASP.NET based frameworks:

### Tabs

 * [Configuration](Configuration-Tab)
 * [Environment](Environment-Tab)
 * [Model Binding](Model-Binding-Tab)
 * [Request](Request-Tab)
 * [Routes](Routes-Tab)
 * [Server](Server-Tab)
 * [Session](Session-Tab)
 
### Package

* [Glimpse AspNet](http://nuget.org/packages/Glimpse.AspNet) - `Install-Package Glimpse.AspNet`

##ASP.NET MVC

In addition to the ASP.NET tabs above, the `Glimpse.Mvc4`, `Glimpse.Mvc3` and `Glimpse.Mvc2` packages add these tabs with functionality specific for Microsoft's ASP.NET MVC framework:

### Tabs

 * [Execution](Execution-Tab)
 * [Model Binding](Model-Binding-Tab)
 * [Metadata](MetaData-Tab)
 * [Views](Views-Tab)

### Packages

* [Glimpse MVC3](http://nuget.org/packages/Glimpse.MVC3) - `Install-Package Glimpse.MVC3`
* [Glimpse MVC4](http://nuget.org/packages/Glimpse.MVC4) - `Install-Package Glimpse.MVC4`
* [Glimpse MVC5](http://nuget.org/packages/Glimpse.MVC5) - `Install-Package Glimpse.MVC5`

## ADO.NET & EF

The `Glimpse.ADO` package adds the SQL tab, which provides insights into the ADO.NET operations that your system is performing. Entity Framework specific packages are available as well for `Glimpse.EF6`, `Glimpse.EF5` and `Glimpse.EF43`.

### Tabs

 * [SQL](SQL-Tab)

### Packages

* [Glimpse EF4.3](http://nuget.org/packages/Glimpse.EF43) - `Install-Package Glimpse.EF43`
* [Glimpse EF5](http://nuget.org/packages/Glimpse.EF5) - `Install-Package Glimpse.EF5`
* [Glimpse EF6](http://nuget.org/packages/Glimpse.EF6) - `Install-Package Glimpse.EF6`

OR if you are just using ADO directly:

* [Glimpse ADO](http://nuget.org/packages/Glimpse.ADO) - `Install-Package Glimpse.ADO`
 
## And More!

Glimpse is an entirely extensible platform, with [many third party tabs available](Extensions-Gallery) to help with many .NET frameworks.