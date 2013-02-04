_Glimpse's documentation is currently in the process of being **rewritten**. If you'd like to be involved in the effort, please see [this post in the Glimpse Developers Mailing list](https://groups.google.com/d/topic/getglimpse-dev/lTWjhTXPkqY/discussion) for further instructions. This is the [[outline|Documentation Outline]] that we are currently trying to work to._

***

Glimpse allows you to take a never before seen look inside your server. Instead of forcing you to go line by line inside your code, Glimpse does the work for you. It tells you exactly what's going on with each request. It's able to summarize your server data in a way that facilitates ease of understanding. Glimpse is the tool that not only lets you follow your code, it combines and displays your data in such a way that the debugging process that once took hours can now take minutes. 

## [[About|About]]
In the simplest terms, what Firebug does for client-side debugging, Glimpse does for server-side debugging. It provides the best view into the inner workings of your application within the server while remaining incredibly easy to install, configure and use. Glimpse allows you to view your application's configuration settings, database connection strings, request pipeline and the server environment details themselves.

* Debug faster: See what your server is really doing under the hood
* Be more productive: Stop setting endless breakpoints trying to catch a problem
* Just works: Once its included, Glimpse just works and doesn't get in your way
* Rich array of plugins: Whether its ASP.NET or MVC, there is probably a plugin for what you want

[[More details...|About]]

## [[Getting Started|Getting started]]
Glimpse has to be added on a per-site basis, not once per server. It does not make any changes outside of your project or web site directory. It can be installed easily via Nuget or manually by referencing the relevant DLLs. To get up and running your simply need to:

1. Install the Glimpse server components.
2. Enable Glimpse for your site on the server.
3. Turn on Glimpse in the browser by setting a cookie.
4. Click on the Glimpse logo in the bottom right hand corner of your page.

[[More details...|Getting started]]

## [[Plugins/Tabs|Default Tabs]]
Each server plugin corresponds to a tab on the client and a data provider on the server. The data on a tab is displayed in a tabular way. In many cases the data has nested sections where one cell is actually another table. Depending on the size of the nested data we display the table right away or just show the beginning of the underlining JSON and you need to 

[[More details...|Default Tabs]]

## [[Extending|Extending]]
The Glimpse team is providing general plugins for ASP.NET and ASP.NET MVC, however it may be beneficial to use additional plugins. Third parties that build frameworks or applications on top of ASP.NET may provide their own plugins to allow an insight in what is happening on the server. 

[[More details...|Extending]]

## [[Contributing|Contributing]]
Glimpse was only made possible by the support and dedication of the community. If you would like to contribute to Marionette's source code, please read the [[guidelines|Contributing]] for pull requests and contributions. Following these guidelines will help make your contributions easier to bring in to the next release.

[[More details...|Contributing]]

## [[Specification|Specification]]
The Glimpse Protocol is what makes Glimpse unique. It may soon like something complicated but in reality it's only a JavaScript object that is interpreted and rendered. The interpretation that occurs simply makes certain assumptions about how data that is structured a particular way should be formatted. In addition to the protocol, there are a variety of endpoints that the server provides and client utilize to provide extended functionality (i.e. ajax detection, historical requests, etc).

[[More details...|Specification]]