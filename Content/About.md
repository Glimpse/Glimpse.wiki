_This page is just an overview, similar to home. Remove or merge_

---

What Firebug does for client-side debugging, Glimpse does for server-side debugging. It provides the best view into the inner workings of your application in the server while remaining easy to install, configure and use. Glimpse lets you view your application's configuration settings, database connection strings, request pipeline and the server environment details themselves.

* Debug faster: See what your server is really doing under the hood
* Be more productive: Stop setting endless breakpoints trying to catch a problem
* Just works: Once it's included, Glimpse just works and doesn't get in your way
* Rich array of plugins: Whether your application is ASP.NET or MVC, there is probably a plugin for what you want

## What is Glimpse?

Glimpse is made up of 3 different parts, which are all extensible and customizable for any platform:

* Glimpse Server Modules: Code on the web server that collects meta data and sends it to the client
* Glimpse Protocol: A specification of that meta data
* Glimpse Client Side Viewer: Code on the web page or in the browser that takes the meta data from the server and displays it to the user

## How does it work?

Glimpse gathers detailed diagnostic information about the behavior and execution of your web application. It collects information on the server with each page request and, before the response is sent, formats that data and sends it as JSON to the client. While it was built with .NET projects in mind, other platforms are also on the horizon. 

As well as offering out-of-the-box debugging information, Glimpse also opens up opportunities to take advantage of diagnostics tools that have been historically neglected or under-utilized such as the Trace object. [More details...](Platform-Structure)

### Advanced features

As if this view into your application wasn't enough, there are even more mind-blowing things you can monitor and discover:

* Remote sessions - Trace and analyse traffic from other devices using a bookmarklet
* Discrete tracing - Analyse traffic from production instances using a bookmarklet to gather data from your customers' browsing
* [Customisable](Extending) - Glimpse is Open Source Software (OSS) so you can improve and adapt it however you want, but by simply creating a new assembly, referencing the `Glimpse.Core.dll` and implementing the `ITab` interface is practically all you need to start creating your own custom plugins and tabs.

## Installing

The easiest way to install Glimpse is to use Visual Studio's NuGet package manager. Simply open NuGet, search for "Glimpse", and pick the ASP.Net webforms or MVC Glimpse package (depending on your application), and click **Install**. Your application's `web.config` file will be updated automatically with Glimpse's minimal configuration.

When you're ready to start using Glimpse, browse to `http://<your-site>/Glimpse.axd` and click **Turn Glimpse On**. See [Getting started](Getting-Started) for more details.