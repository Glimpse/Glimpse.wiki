_Return to this after completing content focused on end users_

---

Glimpse allows for various providers that the platform depends on to be replaced. To take advantage of this functionality, the system allows you to register a service locator that will be used by the platform. Once implemented, as an example, you could replace the default logger, with one of your own in order to unify logging across your system.

## Implementation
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
By looking at the Overridable Types you can see that the platform allows you to replace a variety of types. The below sample will show you how to create a simple locator and how to register it, with the aim of replacing the default logger with your own (simulating a need to unify logging across your system).

### Service Locator
This represents the most simple implementation you could have to return a given instance. In a more complex scenario where you are wanting to return multiple instances, you could use a Dictionary (or like structure) to simplify the implementation. Also note that you could use an IOC container.
```c#
using System;
using System.Collections.Generic;

namespace MvcMusicStore.Framework
{
    public class MyServiceLocator : Glimpse.Core.Framework.IServiceLocator
    {
        private Glimpse.Core.Extensibility.ILogger logger;

        public MyServiceLocator()
        {
            logger = new MyLoggingAdapter(LogManager.GetCurrentClassLogger());
        }

        public T GetInstance<T>() where T : class
        {
            var type = typeof(T);
            if (type == typeof(Glimpse.Core.Extensibility.ILogger))
            {
                return logger as T;
            } 

            return null;
        }

        public ICollection<T> GetAllInstances<T>() where T : class
        {
            return null;
        }
    }
}
```

### Web.Config
Simple example of what your `web.config` would look like with the above locator registered.
```xml
<glimpse defaultRuntimePolicy="On" endpointBaseUri="~/Glimpse.axd" serviceLocatorType="MvcMusicStore.Framework.MyServiceLocator, MvcMusicStore" />
```

### Alternate Logger
This shows how you could implement an alternative `Glimpse.Core.Extensibility.ILogger` to take advantage of your own infrastructure. In this example we are leveraging `Glimpse.Core.Extensibility.LoggerBase`. This does nothing more than provide some default implementations for some of the "additive" methods prescribed by `Glimpse.Core.Extensibility.ILogger`.
```c#
using System;
using System.Collections.Generic;

namespace MvcMusicStore.Framework
{
    public class MyLoggingAdapter : Glimpse.Core.Extensibility.LoggerBase
    {
        private NLog.Logger innerLogger;

        public MyLoggingAdapter(NLog.Logger logger)
        {
            innerLogger = logger;
        }

        public override void Trace(string message)
        {
            innerLogger.Trace(message);
        }

        public override void Debug(string message)
        {
            innerLogger.Debug(message);
        }

        public override void Info(string message)
        {
            innerLogger.Info(message);
        }

        public override void Warn(string message)
        {
            innerLogger.Warn(message);
        }

        public override void Error(string message)
        {
            innerLogger.Error(message);
        }

        public override void Fatal(string message)
        {
            innerLogger.Fatal(message);
        }

        public override void Trace(string message, Exception exception)
        {
            innerLogger.Trace(message, exception);
        }

        public override void Debug(string message, Exception exception)
        {
            innerLogger.Debug(message, exception);
        }

        public override void Info(string message, Exception exception)
        {
            innerLogger.Info(message, exception);
        }

        public override void Warn(string message, Exception exception)
        {
            innerLogger.Warn(message, exception);
        }

        public override void Error(string message, Exception exception)
        {
            innerLogger.Error(message, exception);
        }

        public override void Fatal(string message, Exception exception)
        {
            innerLogger.Fatal(message, exception);
        }
    }
}
```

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