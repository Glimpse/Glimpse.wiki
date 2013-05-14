# Extensions Gallery

Before leveraging the [Glimpse extensibility model](Extensibility) to add functionality to Glimpse, first check to see if someone already has.

There are three ways to find Glimpse extensions:

## 1. NuGet.org

Searching [NuGet.org for 'Glimpse'](http://nuget.org/packages?q=Glimpse) reveals many Glimpse packages. Unfortunately, packages that have nothing to do with Glimpse, but have the word 'glimpse' in their metadata, also appear in the search results.

## 2. GetGlimpse.com

Because of the way NuGet.org search works, the Glimpse website maintains [a more precise list of Glimpse extensions](http://getglimpse.com/Packages) with links back to NuGet.org. Unfortunately, packages downloaded directly from NuGet.org itself do not "auto install", for that you need a package feed.

## 3. Glimpse Extensions Feed

A [curated package feed of Glimpse extensions](http://www.myget.org/F/glimpsegallery/) is available. Adding the package feed to Visual Studio is the easiest way to keep up to date with new Glimpse extensions and updates.

The feed can be added to Visual Studio by going to `Tools > Library Package Manager > Package Manager Settings > Package Sources` and adding a source named `Glimpse Extensions Gallery` pointing to [`http://www.myget.org/F/glimpsegallery/`](http://www.myget.org/F/glimpsegallery/).

To make adding the package feed even easier, GetGlimpse.com participates in [Package Source Discovery](http://psd.myget.org/). Simply open `Package Manager Console` and issue the following commands:

    Install-Package DiscoverPackageSources
    Discover-PackageSources -Url "http://getGlimpse.com"

An additional package source will now be available in Visual Studio full of Glimpse Extensions!

![Glimpse Extension Gallery](//raw.github.com/wiki/Glimpse/Glimpse/images/glimpseExtensionGallery.png)