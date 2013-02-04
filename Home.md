_Glimpse's documentation is currently in the process of being rewritten. If you'd like to be involved in the effort, please see [this post in the Glimpse Developers Mailing list](https://groups.google.com/d/topic/getglimpse-dev/lTWjhTXPkqY/discussion) for further instructions._

## Overview 
Glimpse allows you to take a never before seen look inside your server. Instead of forcing you to go line by line inside your code, Glimpse does the work for you. It tells you exactly what's going on with each request. It's able to summarize your server data in a way that facilitates ease of understanding. Glimpse is the tool that not only lets you follow your code, it combines and displays your data in such a way that the debugging process that once took hours can now take minutes. 

## About
In the simplest terms, what Firebug does for client-side debugging, Glimpse does for server-side debugging. It provides the best view into the inner workings of your application within the server while remaining incredibly easy to install, configure and use. Glimpse allows you to view your application's configuration settings, database connection strings, request pipeline and the server environment details themselves.

* Debug faster: See what your server is really doing under the hood
* Be more productive: Stop setting endless breakpoints trying to catch a problem
* Just works: Once its included, Glimpse just works and doesn't get in your way
* Rich array of plugins: Whether its ASP.NET or MVC, there is probably a plugin for what you want

[[More details...|Why use Glimpse]]

## Getting Started
Glimpse has to be added on a per-site basis, not once per server. It does not make any changes outside of your project or web site directory. It can be installed easily via Nuget or manually by referencing the relevant DLLs. To get up and running your simply need to:

1. Install the Glimpse server components.
2. Enable Glimpse for your site on the server.
3. Turn on Glimpse in the browser by setting a cookie.
4. Click on the Glimpse logo in the bottom right hand corner of your page.

[[More details...|Getting started with Glimpse]]

## Customizing Glimpse

## Contributing

## Platform Specification

### Endpoints
The relationship between the client and server is facilitated by the client being able to depend on the server providing a fixed set of Resource Endpoints. These endpoints server not only content assets like images, scripts, etc but there is a Data Endpoint that's sole purpose is to provide the client with the request data it needs to operate. 

  * [[Resource|Resource Endpoints]] (draft)
  * [[Data|Data Endpoint]] (draft)

### Schema
Part of what makes Glimpse simple for Plugin authors to get their data rendering in Glimpse, is the simplicity of the Glimpse Schema. This Schema is very logical and easy to follow. By default, it will render a table of results that looks how the data is structured in Json. For the actual specification please see the below.

  * [[Simple|Simple Layout]] (draft)
  * [[Structured|Structured Layout]] (draft)

### Update Notification
Supports the client's ability to check if new updates are available for any of its plugins. 

  * [[Notification|Update Notification]] (draft)