Once you've [installed](installing) Glimpse, you need to enable it on both the server and the client.

###Enabling Glimpse on the server

If you installed using NuGet, the Glimpse `defaultRuntimePolicy` should have been added to `web.config` automatically. Otherwise, add this to `web.config`:

`<glimpse defaultRuntimePolicy="On" endpointBaseUri="~/Glimpse.axd"/>`

To enable Glimpse, set the `defaultRuntimePolicy` to `On`. To disable Glimpse completely, set it to `Off`. See [Configuring runtime policy](Configuration#configuring-runtime-policy) for other options for the runtime policy.

###Enabling Glimpse on the client

Browse to the `endpointBaseUri`, which defaults to `http://<your-site>/Glimpse.axd`, and click **Turn Glimpse On**. When you go to `http://<your-site>/`, the [Glimpse panel](Using-glimpse#navigating-the-glimpse-panel) should appear in the lower right corner.

You can also turn Glimpse off at the `endpointBaseUri` by clicking **Turn Glimpse Off**.

### Glimpse bookmarklets

You can use the buttons on the `endpointBaseUri` page as [bookmarklets](//en.wikipedia.org/wiki/Bookmarklet) to simplify turning Glimpse on and off.

In Firefox:
* Drag the button onto your bookmarks toolbar
* Right-click the button and select **Bookmark This Link**.

In Chrome:
* Drag the button onto your bookmarks toolbar.

In Internet Explorer 9:
* Drag the button onto your bookmarks toolbar
* Right-click the button and select **Add to favorites**. In the **Create in** drop down, select **Favorites Bar**.

Next: [Explore the Glimpse interface](Using-Glimpse).