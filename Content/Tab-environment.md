_Just a lite scrubing. Ensure consistency_

---

The Environment tab provides information about the server that responded to the request. This tab is particularly useful in web farm/load balanced scenarios, when it can be difficult to know which server handled the request.

## Layout
[IMAGE - Screen shot]

1. Key: The key column list the names of values pertinent to the server that responded to the request
1. Value: The value for the given key. Some values require additional explanation:
    * Machine Name: Name of the machine that the site is running on
    * Booted: When the machine was last booted
    * Operating system: Current running Operating System
    * .NET Framework: The version of the .NET Framework that is running the site
    * Web Server: What web server is running (in this case Visual Studio's Web Dev Server is running)
    * Intergrated Pipeline: Whether the site is running in Intergrated Pipeline mode or not
    * Debugging: Shows the value of <system.web>/<compilation debug="... in web.config, on a production server this should be set to 'false'
    * Current Trust Level: Trust level that the site is operated in
    * Process: Information about the worker process that is running the site
    * Timezone: Information about the timezone set on the server.
    * System Assemblies: Lists assemblies loaded in memory that have names starting with System.* or Microsoft.*
    * Application Assemblies: Lists all other assemblies loaded in memory

## Frequently Asked Questions

* **I'm seeing 1 or more DLL's under the Application Assemblies section that have names begining with "App_Web_", what are these?**
    * Each folder containing htmlcs, aspx, or ascx files will compile into a dll prefixed with App_Web. The compiler generates special filenames to avoid naming collisions.
* **I'm seeing other files with funny names?**
    * These are most likely assemblies that have been dynamicly generated at run time and contain proxy classes. Frameworks such as Entity Framework offten use such techniques.