The SQL tab displays any activity it can from ADO.NET. 

![Configuration Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTab.png)

### Errors Logging
![Error Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTabError.png) 

### Transactions Tracking
![Transactions](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTabTransactions.png) 

### Timeline Intergration
![Timeline](//raw.github.com/wiki/Glimpse/Glimpse/images/sqlTabTimeline.png) 

## Layout

1. **Connections** and how long each connection is opened for
1. **Commands** associated with those Connections, number of records affected, how long the command took to execute and any errors that may have occurred 
1. **Transactions** and which commands are associated with those Transactions and end status 
1. **Timeline:** Additionally, the connection and command timing information is feed into the timeline, filling previously undefined gaps 
 
## Tips and tricks

### Installing the right package 

If you just download the ADO package, but you are running Entity Framework you will have an exception raised. We have tried our best to make this not the case, but this is a limitation enforced on us by Entity Framework. So good rule of thumb, if you are using Entity Framework download the relevant EF package not just the ADO package.

Also, just because you have a `Glimpse.MVC` package installed doesn't mean you automatically get the SQL tab. You need to download the `Glimpse.EF` (or `Glimpse.ADO`) packages separately.

### Getting Glimpse to work with manual created SQL Connections/Commands 

To retrieve data for the SQL tab, Glimpse attaches itself by providing its own [`GlimpseDbProviderFactory`](https://github.com/Glimpse/Glimpse/blob/master/source/Glimpse.Ado/AlternateType/GlimpseDbProviderFactory.cs) which wraps the standard ones.  This lets it collect information about how you're using your data connections.

If you're not using an ADO connection that uses the [`DbProviderFactories`](http://msdn.microsoft.com/en-us/library/system.data.common.dbproviderfactories.aspx) as part of its infrastructure, Glimpse won't collect any data for the SQL tab (out of the box). You can fix this by manually providing a Glimpse-wrapped `IDbConnection`.

To find out more about setting this up, read the following:

 - [Manual ADO Integration](Manual-ADO-Integration)