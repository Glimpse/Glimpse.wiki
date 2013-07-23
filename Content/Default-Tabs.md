The diagnostics information displayed in the Glimpse panel is organised into tabs. Each tab contains data specific to various server side concerns, and comes as part of a NuGet package.

##Universal

These tabs are part of the core `Glimpse` package, and so are always part of a Glimpse installation. They are not specific to any web development framework. These tabs fall into two categories:

###Control

These tabs allow you to change the HTTP request that Glimpse is currently displaying information for. Unlike all the other tabs, they don't display diagnostics information.

 * [Ajax](Ajax-Tab)
 * [History](History-Tab)

###Diagnostics

 * [Timeline](Timeline-Tab)
 * [Trace](Trace-Tab)

##ASP.NET

The `Glimpse.AspNet` package adds these tabs to Glimpse, which can be used for diagnosing problems common to ASP.NET based frameworks:

 * [Configuration](Configuration-Tab)
 * [Environment](Environment-Tab)
 * [Request](Request-Tab)
 * [Routes](Routes-Tab)
 * [Server](Server-Tab)
 * [Session](Session-Tab)
 
##ASP.NET MVC

In addition to the ASP.NET tabs above, the `Glimpse.Mvc4`, `Glimpse.Mvc3` and `Glimpse.Mvc2` packages add these tabs with functionality specific for Microsoft's ASP.NET MVC framework:

 * [Execution](Execution-Tab)
 * [Model Binding](Model-Binding-Tab)
 * [Metadata](MetaData-Tab)
 * [Views](Views-Tab)

##ADO.NET

The `Glimpse.ADO` package adds the SQL tab, which provides insights into the ADO.NET operations that your system is performing. Entity Framework specific packages are available as well for `Glimpse.EF6`, `Glimpse.EF5` and `Glimpse.EF43`.

 * [SQL](SQL-Tab)

##And More!

Glimpse is an entirely extensible platform, with [many third party tabs available](Extensions-Gallery) to help with many .NET frameworks.