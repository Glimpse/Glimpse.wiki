Once you’ve [enabled Glimpse](Setting-up#enabling-glimpse) on the server and the client, the Glimpse bar appears in the lower right corner of your web application.

## Navigating the Glimpse bar

The bar contains basic HTTP and Ajax details about the page that has just loaded.

![Glimpse Bar](http://dillieodigital.files.wordpress.com/2013/07/glimpsebar.png)

Hover over the HTTP section to see more information about the HTTP request:

![Glimpse Bar HTTP Details](http://dillieodigital.files.wordpress.com/2013/07/glimpsebarhttp.png)

Similarly, hover over the AJAX section to see more information about the AJAX requests:

![Glimpse Bar AJAX Details](http://dillieodigital.files.wordpress.com/2013/07/glimpsebarajax.png)

For more in-depth information, open the full Glimpse panel by clicking on the Glimpse icon on the right. 

##Navigating the Glimpse panel

In the panel, pick a tab to investigate. See [Default tabs](default-tabs) for information the tabs that come with Glimpse by default.

![Glimpse Panel](http://dillieodigital.files.wordpress.com/2013/07/glimpseconsole.png)

You can resize the panel by dragging the top edge up or down.

If a tab has the **?** icon on the top right of the Glimpse panel, you can click **?** to see documentation about that tab. If there's no icon, get in touch with the creator of the tab (via NuGet or GitHub) to ask for documentation.

Note: If you click the **Shut down** icon, you'll need to [re-enable Glimpse](Setting-up#enabling-glimpse) when you want to use it again.

## Status Bar

Glimpse displays diagnostics information for one HTTP request at a time. 

The Status Bar, on the top left of the Glimpse panel, shows the URL of the request Glimpse is currently displaying, and the name of the client that made the request. By default, it also shows the name and version of the browser that made the request.

Use the Ajax and History tabs, on the far right, to change the HTTP request that Glimpse is displaying information for.

![Glimpse Status Bar](http://dillieodigital.files.wordpress.com/2013/07/glimpsestatusbars.png)