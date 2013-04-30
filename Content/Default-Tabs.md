# Tabs

The diagnostics information displayed in the Glimpse panel is separated across many tabs. Each tab contains data specific to various server side concerns, and comes as part of a NuGet package.

## ASP.NET

The `Glimpse.AspNet` package adds the following tabs to Glimpse, useful for diagnosing problems common to ASP.NET based frameworks.

 * [Configuration](Configuration-Tab)
 * [Environment](Environment-Tab)
 * [Request](Request-Tab)
 * [Routes](Routes-Tab)
 * [Server](Server-Tab)
 * [Session](Session-Tab)
 
## ASP.NET MVC

In addition to the ASP.NET tabs above, the `Glimpse.Mvc4`, `Glimpse.Mvc3` and `Glimpse.Mvc2` packages add tabs with functionality specific for Microsoft's ASP.NET MVC framework.

 * [Execution](Execution-Tab)
 * [Model Binding](Model-Binding-Tab)
 * [Metadata](MetaData-Tab)
 * [Views](Views-Tab)

## ADO.NET

A SQL tab is available via the `Glimpse.ADO` package which provides insights into the various ADO.NET operations that your system is performing. Entity Framework specific packages are available as well for `Glimpse.EF6`, `Glimpse.EF5` and `Glimpse.EF43`.

 * [SQL](SQL-Tab)

## Universal

Several Glimpse tabs are part of the core `Glimpse` package, and are thus universal. These tabs fall into two categories:

### Diagnostics

Universal diagnostics tabs are not specific to ASP.NET or any given web development framework.

 * [Timeline](Timeline-Tab)
 * [Trace](Trace-Tab)

### Control

There are two special universal tabs, which don't provide diagnostics information themselves, but rather provide a mechanism to change the HTTP request that Glimpse is displaying data for at any given time.

 * [Ajax](Ajax-Tab)
 * [History](History-Tab)

## And More!

 Glimpse is an entirely extensible platform, with [many third party tabs available](Extensions-Gallery) to help with many .NET frameworks.