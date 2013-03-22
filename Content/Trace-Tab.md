#Trace

The Trace tab shows any messages traced to `System.Diagnostics.Trace` or `System.Diagnostics.Debug` during the lifetime of the HTTP request.

![Trace Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/traceTab.png)

## Tips & Tricks

### TraceSoure Support

The Trace tab can support messages traced from instances of `System.Diagnostics.TraceSource` as well.

Configure the `<system.diagnostics>` section in `web.config`:

```
<system.diagnostics>
  <sources>
    <source name="Example Source" switchName="sourceSwitch" switchType="System.Diagnostics.SourceSwitch">
      <listeners>
        <add name="GlimpseListener"/>
      </listeners>
    </source>
  </sources>
  <switches>
    <add name="sourceSwitch" value="Warning"/>
  </switches>
  <sharedListeners>
    <add name="GlimpseListener" type="Glimpse.Core.TraceListener, Glimpse.Core"/>
  </sharedListeners>
</system.diagnostics>
```

Once configured, write messages with a properly named instance of `TraceSource`:

```
var traceSource = new TraceSource("Example Source");
traceSource.TraceEvent(TraceEventType.Warning, 0, "Log message text...");
```