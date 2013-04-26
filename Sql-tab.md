This SQL tab displays any activity it can from the within ADO.NET. 



**Note:** Due to the way in which ADO works, are can't pick up on all activity, but if you are using `DbProvidierFacotries` or any data access framework with a Glimpse plugin (like Entity Framework) we have you covered.

### Relevant packages
As usual, to get up and running simply go to Nuget and download the relevant package:

* [Glimpse EF4.3](http://nuget.org/packages/Glimpse.EF43) – Install-Package Glimpse.EF43
* [Glimpse EF5](http://nuget.org/packages/Glimpse.EF5) – Install-Package Glimpse.EF5
* [Glimpse EF6](http://nuget.org/packages/Glimpse.EF6) – Install-Package Glimpse.EF6

OR if you are just using ADO directly:

* [Glimpse ADO](http://nuget.org/packages/Glimpse.ADO) – Install-Package Glimpse.ADO 

**Note:** If you just download the ADO package, but you are running Entity Framework you will have an exception raised. We have tried our best to make this not the case, but this is a limitation enforced on us by Entity Framework. So good rule of thumb, if you are using Entity Framework download the relevant EF package not just the ADO package.

Also, just because you have a `Glimpse.MVC` package installed doesn't mean you automatically get these packages. You need to download the `Glimpse.EF` (or `Glimpse.ADO`) packages separately.

