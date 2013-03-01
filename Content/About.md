_This page is just an overview, similar to home. Remove or merge_

---

In the simplest terms, what Firebug does for client-side debugging, Glimpse does for server-side debugging. It provides the best view into the inner workings of your application within the server while remaining incredibly easy to install, configure and use. Glimpse allows you to view your application's configuration settings, database connection strings, request pipeline and the server environment details themselves.

* Debug faster: See what your server is really doing under the hood
* Be more productive: Stop setting endless breakpoints trying to catch a problem
* Just works: Once its included, Glimpse just works and doesn't get in your way
* Rich array of plugins: Whether its ASP.NET or MVC, there is probably a plugin for what you want

## What is Glimpse
Fundamentally Glimpse is made up of 3 different parts, all of which are extensible and customizable for any platform:

* Glimpse Server Modules – Code on the web server that collects meta data and sends it to the client.
* Glimpse Protocol – A specification of that meta data.
* Glimpse Client Side Viewer – Code on the web page or in the browser that takes the meta data from the server and displays it to the user.

## What Does It Do
Glimpse gathers detailed diagnostic information about the behavior and execution of your web application. While it has been built with .Net projects in mind, other platforms are also on the horizon. Glimpse works by collecting information on the server with each page request and, before the response is sent, formats that data and sends it as JSON to the client.

Aside from offering out-of-the-box debugging information, it also opens up opportunities to take advantage of diagnostics tools that have been historically neglected or under-utilized such as the Trace object.

[More details...](Platform-Structure)

### Advanced Features

As if this view into your application wasn't enough, there are even more mind-blowing things you can monitor and discover:

* Remote Sessions - Trace and analyse traffic from other devices using a bookmarklet
* Discrete Tracing - Analyse traffic from production instances using a bookmarklet to gather data from your customers' browsing
* [Customisable](Extending) - Glimpse is Open Source Software (OSS) so you can improve and adapt it however you want, but by simply creating a new assembly, referencing the `Glimpse.Core.dll` and implementing the `ITab` interface is practically all you need to start creating your own custom plugins and tabs.

## Installation
Installing Glimpse is incredibly easy. It can be installed manually but by far the easiest way is to use Visual Studio's Nuget package manager. Simply open Nuget and search the online package site for "Glimpse". Depending on whether you're building an ASP.Net webforms or MVC site, pick the appropriate package and click the corresponding Install button. Nuget will download and install Glimpse in your solution.

When you're ready to start using Glimpse, simply browse to `http://your-application-url/Glimpse.axd` and click "Turn Glimpse On".

[More details...](Getting-Started)