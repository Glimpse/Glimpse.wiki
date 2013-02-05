Glimpse allows for various providers that the platform depends on to be replaced. To take advantage of this functionality, the system allows you to register a service locator that will be used by the platform. Once implemented, as an example, you could replace the default logger, with one of your own in order to unify logging across your system.

## Implantation
To provider you own Service Locator you first need to implement the `Glimpse.Core.Framework.IServiceLocator` interface. This interface defines methods to implement a service locator. It is the means by which authors can provide alternative implementations to the default ones which the system will use by default. Primary extension injection mechanism.

Once implemented and registered, the newly created class will be queried at various stages to see if it has an instance of a given type - this is done by calling the `GetInstance` or `GetAllInstance` method.

## Registering 
Once you have an implementation `IServiceLocator` the platform will use any instance that the new service location returns to override default type resolution for that given type. To register your class, simply adjust your `web.config` to include the `serviceLocatorType` property:

```xml
<glimpse defaultRuntimePolicy="On" endpointBaseUri="~/Glimpse.axd" serviceLocatorType="{Namespace.Type, AssemblyName}">
     <!-- Additional Glimpse configuration nodes -->
</glimpse>
```

## Common Usages

## Overridable Types
The following types, `GetInstance` is called and it is valid only to return one implementation of the interface to be returned:
* `ILogger` - Definition of the internal logger that will used by the system.
* `ISerializer` - Definition for a provider that can serialize complex objects to JSON.
* `IGlimpseRuntime` - Defines methods to implement the Glimpse runtime.
* `IFrameworkProvider` - Defines methods to required to implement a Glimpse framework provider. Framework providers allow Glimpse to work generically against any .NET based web development framework.
* `ResourceEndpointConfiguration` - Defines methods to implement a resource endpoint configuration.
* `IHtmlEncoder` - Definition for a html encoder.
* `IPersistenceStore` - Defines methods to implement a store that Glimpse can use to persist requests.
* `IGlimpseConfiguration` - Defines properties to provide access to system providers, stores, collections, factories, etc.

For these types, `GetAllInstance` is called and it is valid for many implementations of the interface to be returned:
* `ITab` -  Definition for an object which will be represented in the UI as a Tab. To operate you simply need to implement this interface and return an object graph that you would like to view.
* `IClientScript` - Defines methods to injects &lt;script&gt; tags into page responses.
* `IPipelineInspector` - Definition of a pipeline inspector that runs during startup. This provides the means by which a Tab can setup any listeners, proxies, etc that are needed to gather the data needed the corresponding `ITab`. 
* `IResource` - Provides Glimpse clients with data and assets for rendering to the end user.
* `IRuntimePolicy` - Controls the operations Glimpse is allowed to do an Http request.
* `ISerializationConverter` - Definition for a converter that will provide a custom object representation to serialize for the supported types.
