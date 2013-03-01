# Views

The Views tab displays all calls made to configured View Engine(s) and View(s).

![Views Tab](//raw.github.com/wiki/Glimpse/Glimpse/images/viewsTab.png)

## Tips & Tricks

### Unused View Engines

In ASP.NET MVC, two view engines are registered by default (`WebFormsViewEngine` and `RazorViewEngine`). In most cases, web applications only use one of these engines. View engines can be removed as shown:

```
// Clear all registered view engines
ViewEngines.Engines.Clear();
// Add back in just the Razor view engine
ViewEngines.Engines.Add(new RazorViewEngine());
```