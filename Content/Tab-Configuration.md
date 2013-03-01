# Configuration

The Configuration tab displays `web.config` entries that are helpful during the course of debugging.

![Configuration Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/configurationTab.png)

The Configuration tab shows the [XPath](http://en.wikipedia.org/wiki/XPath) query (**Key**) to a given element in `web.config` and the element's corresponding values in the **Value** column.

The Configuration tab is not currently extensible, but out of the box will display:

1. **AppSettings**: Any configured app settings.
2. **ConnectionStrings**: Any configured connection strings, with passwords masked.
3. **Authentication**: Web application authentication settings.
4. **RoleManager**: Configuration of the current `RoleProvider`.
5. **CustomErrors**: Configuration of custom errors.
6. **HttpModules**: A listing of all HTTP modules, including modules included in upstream configuration files.
7. **HttpHandlers**: A listing of all HTTP handlers, including handlers included in upstream configuration files.