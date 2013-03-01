# Environment

The Environment tab provides information about the server that responded to the selected HTTP request. This tab is particularly useful in web farm/load balanced scenarios, when it can be difficult to know which server handled the request.

![Environment Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/environmentTab.png)

The Environment tab displays categories of configuration information (**Key**) for a server along with relevant values in the **Value** column.

The categories include:

1. **Machine** - Information about the server that responded to the HTTP request.
2. **Web Server** - Information about the web server *software* that responded to the HTTP request.
3. **Framework** - Information about the configuration of the Microsoft .NET runtime that executed the HTTP request.
4. **Process** - Information about the worker process that is running the web application.
5. **Time Zone** - Information about the time zone set on the server.
6. **Application Assemblies** -	Lists all non-System and non-Microsoft assemblies loaded into memory. 
7. **System Assemblies** - Lists assemblies loaded in memory that have names starting with System.* or Microsoft.*.