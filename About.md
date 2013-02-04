In the simplest terms, what Firebug does for client-side debugging, Glimpse does for server-side debugging. It provides the best view into the inner workings of your application within the server while remaining incredibly easy to install, configure and use.

At its most basic level, Glimpse allows you to view your application's configuration settings, database connection strings, request pipeline and the server environment details themselves.

## Key Features

The Glimpse interface is organised into logical, easy to understand tabs:

* Ajax - [link bullet to actual page] [brief description of each tab's function]
* Binding
* Config
* Environment
* Execution
* Metadata
* Request
* Routes
* Server
* Session
* Timeline
* Trace
* Views

### Advanced Features

As if this view into your application wasn't enough, there are even more mind-blowing things you can monitor and discover:

* Aim Sessions - Trace and analyse traffic from other devices using a bookmarklet
* Discrete Tracing - Analyse traffic from production instances using a bookmarklet to gather data from your customers' browsing
* Customisable - Glimpse is Open Source Software (OSS) so you can improve and adapt it however you want, but by simply creating a new assembly, referencing the Glimpse.Core.dll and implementing the IGlimpsePlugin interface is practically all you need to start creating your own custom plugins and tabs.

## What Does It Do?

Glimpse allows you to gather detailed diagnostic information about the behaviour and execution of your web application. While it has been built with .Net projects in mind, other platforms are also on the horizon. Glimpse works by collecting information on the server with each page request and, before the response is sent, formats that data and sends it as JSON to the client.

Aside from offering out-of-the-box debugging information, it also opens up opportunities to take advantage of diagnostics tools that have been historically neglected or under-utilised such as the Trace object.

## Installation

Installing Glimpse is incredibly easy. It can be installed manually but by far the easiest way is to use Visual Studio's Nuget package manager. Simply open Nuget and search the online package site for "Glimpse". Depending on whether you're building an ASP.Net webforms or MVC site, pick the appropriate package and click the corresponding Install button. Nuget will download and install Glimpse in your solution.

When you're ready to start using Glimpse, simply browse to http://your-application-url/Glimpse.axd and click "Turn Glimpse On".

## The Bottom Line

Glimpse empowers the web developer with an information-rich, comprehensive view into the entire breadth of the application, making your task easier and more productive.