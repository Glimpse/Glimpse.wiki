_This page used the old terminolgy and looks like it should be merged in with another page._

---

Once you have competed your plugin, there are extra features which you might want to take advantage of. You can take advantage of these features as needed and take the form of a number of different interfaces. These provide functions like, links in the UI that reference Documentation for the plugin, controlling how the layout of the plugin renders, etc.

## IDocumentation
Allows a `ITab` to define what URI it should use if the Tab has supporting documentation. If this interface isn't implemented on a `ITab` no documentation will be.

## ITabLayout
Definition for how the layout of a given object can be controlled. When implementing a layout, `Glimpse.Core.Tab.Assist.TabLayout` can be used to make creating the required objects easier.

[[More details...|Tab Layouts]]

## ITabSetup
Definition which allows a tab to inject any hooks it needs within the system. If this interface isn't implemented on a `ITab` no documentation will be provided.

## IKey
Provides implementers a means to override the automatically generated key for an object. `IKey` is used by `ITab` and `IResource` implementations that need consistent and predictable key names for client side interaction. All keys, rather dynamically generated or specified with `IKey` have spaces (' ') and periods ('.') removed, and are converted to lower case for consistency and simplification of JavaScript access.

## ISerializationConverter
Definition for a converter that will provide a custom object representation to serialize for the supported types. When implemented, a serialization converter will be discovered and added to the collection of serialization converters. 