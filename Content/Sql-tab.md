The SQL tab displays any activity it can from ADO.NET. 

![Configuration Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTab.png)

**Errors**
![Error Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTabError.png) 

**Transactions**
![Transactions](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTabTransactions.png) 

**Timeline**
![Timeline](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTabTimeline.png) 

## Layout

1. **Connections** and how long each connection is opened for
1. **Commands** associated with those Connections, number of records affected, how long the command took to execute and any errors that may have occurred 
1. **Transactions** and which commands are associated with those Transactions and end status 
1. **Timeline:** Additionally, the connection and command timing information is feed into the timeline, filling previously undefined gaps 

## Relevant Packages

As usual, to get up and running simply go to Nuget and download the relevant package:

* [Glimpse EF4.3](http://nuget.org/packages/Glimpse.EF43) – Install-Package Glimpse.EF43
* [Glimpse EF5](http://nuget.org/packages/Glimpse.EF5) – Install-Package Glimpse.EF5
* [Glimpse EF6](http://nuget.org/packages/Glimpse.EF6) – Install-Package Glimpse.EF6

OR if you are just using ADO directly:

* [Glimpse ADO](http://nuget.org/packages/Glimpse.ADO) – Install-Package Glimpse.ADO 

**Note:** If you just download the ADO package, but you are running Entity Framework you will have an exception raised. We have tried our best to make this not the case, but this is a limitation enforced on us by Entity Framework. So good rule of thumb, if you are using Entity Framework download the relevant EF package not just the ADO package.

Also, just because you have a `Glimpse.MVC` package installed doesn't mean you automatically get these packages. You need to download the `Glimpse.EF` (or `Glimpse.ADO`) packages separately.

## Technical Details
As you might know, most of the EF’s infrastructure ends up leveraging ADO's `DbProviderFactory` infrastructure. As such, this is the where we tap in and from this, we get a fair amount for free (this what also happens to be how we get the build of our raw ADO support).

We also tap into the `DbConnectionFactory` and in Entity Framework 6 we tap `IDbProviderFactoryService` and DbProviderServices via the new `IDbDependencyResolver` infrastructure the EF team has provided. With this I believe we catch the majority of use cases.

For those using Entity Framework or using `DbProviderFactory` already you shouldn't have to change any of your code.

**Important note:** If you happen to use EF in you App_Start, EF gets initialized before Glimpse has a chance to set up. In this case, you will need to include the following lines before your first query runs (an example of how this is used can be found here):

    Glimpse.Settings.Initialize.Ado();
    Glimpse.Settings.Initialize.EF();

**Note:** Due to the way in which ADO works, we can't pick up on all activity, but if you are using `DbProviderFactories` or any data access framework with a Glimpse plugin (like Entity Framework) we have you covered.