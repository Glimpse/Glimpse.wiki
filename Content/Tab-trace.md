_Just a lite scrubing. Ensure consistency_

---

The Trace tab shows any messages traced to System.Diagnostics.Trace or Debug.

## Layout
[IMAGE - Screen shot]

1. Message: The message that was traced
1. Category: The category level of message
1. From First: The duration, in milliseconds, from when the first trace message
1. From Last: The duration, in milliseconds, from when the previous trace message

## Frequently Asked Questions
* What type of Tracing does Glimpse support?
    * Glimpse supports the standard set of System.Diagnostics Trace and Debug methods:
        * Trace.TraceWarning("...") : void
        * Trace.TraceError("...") : void
        * Trace.TraceInformation("...") : void
        * See full list of [Trace methods on MSDN](http://msdn.microsoft.com/en-us/library/system.diagnostics.trace.aspx)
        * Debug.TraceWarning("...") : void
        * Debug.TraceError("...") : void
        * Debug.TraceInformation("...") : void
        * See full list of [Debug methods on MSDN](http://msdn.microsoft.com/en-us/library/system.diagnostics.debug.aspx)
    * In addition, we support several different methods off the static GlimpseTrace class. It provides extended and wrapped up functionality. Some methods include:
        * Glimpse.Core.Extensibility.GlimpseTrace.Info("...") : void
        * Glimpse.Core.Extensibility.GlimpseTrace.Warn("...") : void
        * Glimpse.Core.Extensibility.GlimpseTrace.Error("...") : void
        * Glimpse.Core.Extensibility.GlimpseTrace.Fail("...") : void
        * Glimpse.Core.Extensibility.GlimpseTrace.Time("...") : IDisposable
    * Messages on the Trace tab are automatically styled, based on Category, like this:

[IMAGE - Icons]