In addition to being open source, Glimpse is also highly extensible. Many community built extensions are already available in the [Glimpse Extensions Gallery](Extensions-Gallery), but further customizations are required, here are a few ways that Glimpse's behavior can be modified and extended.

## Server Side 
Glimpse can be extended with .NET code right from a web application or a referenced assembly. Common points of extension include:

 1. [Custom Tabs](Custom-Tabs) allow additional tabs can be added to the Glimpse client by implementing the `ITab` interface.
 2. [Custom Runtime Policies](Custom-Runtime-Policy) harden (or soften) the rules used for when Glimpse should be run through the use of custom `IRuntimePolicy` implementations. 

Full server side [API documentation](https://github.com/Glimpse/Glimpse/raw/master/source/Glimpse.Core.Net45/NuSpec/docs/Glimpse.Core.Documentation.chm) is available as a downloadable `.CHM` file.

### ADO Integration
If you're having trouble seeing your data in the SQL tab, you may need to set up [ADO Integration](ADO-Integration) manually.

## Client Side 
The Glimpse client has a extensibility model which can be used to customise the look and feel of your tabs, make client side observations about the browser or inspect how various client side frameworks are operating. Currently, the APIs are very well documented and if you interested in learning more please [reach out to us](http://getglimpse.com/Community).

## Porting to Other Platforms
Efforts of varying maturity have begun to port the Glimpse server to [PHP](https://github.com/Glimpse/Glimpse.PHP), [Rack (Ruby)](https://github.com/Glimpse/Glimpse.Rack), [WSGI (Python)](https://github.com/Glimpse/Glimpse.WSGI) and [Connect (Node.js)](https://github.com/mwilliamson/node-glimpse-connect).

Documentation has been contributed by [@mwilliamson](https://github.com/mwilliamson) covering [the basics of creating a server port](Server-Port).