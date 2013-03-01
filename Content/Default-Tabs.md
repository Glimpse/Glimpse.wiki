# Tabs

The diagnostics information displayed in the Glimpse panel is separated across many tabs. Each tab contains data specific to various server side concerns, and comes as part of a NuGet package.

## ASP.NET

The `Glimpse.AspNet` package adds the following tabs to Glimpse, useful for diagnosing problems common to ASP.NET based frameworks.

 * [Configuration](Tab-Configuration)
 * [Environment](Tab-Environment)
 * [Request](Tab-Request)
 * [Routes](Tab-Routes)
 * [Server](Tab-Server)
 * [Session](Tab-Session)
 
## ASP.NET MVC

In addition to the ASP.NET tabs above, the `Glimpse.Mvc3` and `Glimpse.Mvc2` packages add tabs with functionality specificy for Microsoft's ASP.NET MVC framework.

 * [Execution](Tab-Execution)
 * [Model Binding](Tab-Model-Binding)
 * [Metadata](Tab-MetaData)
 * [Views](Tab-Views)

## Universal

Several Glimpse tabs are part of the core `Glimpse` package, and are thus universal. These tabs fall into two categories:

### Diagnostics

Universal diagnostics tabs are not specific to ASP.NET or any given web development framework.

 * [Timeline](Tab-Timeline)
 * [Trace](Tab-Trace)

### Control

There are two special universal tabs, which don't provide diagnostics information themselves, but rather provide a mechanism to change the HTTP request that Glimpse is displaying data for at any given time.

 * [Ajax](Tab-Ajax)
 * [History](Tab-History)

## And More!

 Glimpse is an entirely extensible platform, with many third party tabs available to help with many .NET frameworks.