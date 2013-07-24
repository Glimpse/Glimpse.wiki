Once you’ve [enabled Glimpse](Setting-up#enabling-glimpse) on the server and the client, the Glimpse heads-up display appears in the lower right corner of your web application.

## The heads-up display

The heads-up display contains basic HTTP and Ajax details about the page that has just loaded.

![Glimpse Bar](http://dillieodigital.files.wordpress.com/2013/07/glimpsebar.png)

// TODO: retake screenshot

Hover over a section to see more information about the request:

![Glimpse Bar HTTP Details](http://dillieodigital.files.wordpress.com/2013/07/glimpsebarhttp.png)

![Glimpse Bar AJAX Details](http://dillieodigital.files.wordpress.com/2013/07/glimpsebarajax.png)

// TODO: Host section screenshot.

For more in-depth information, open the full Glimpse panel by clicking on the Glimpse icon on the right. 

##The full panel

![Glimpse Panel](http://dillieodigital.files.wordpress.com/2013/07/glimpseconsole.png)

In the panel, pick a tab to investigate. You can resize the panel by dragging the top edge up or down, and go back to the bar view by clicking the **Minimize** icon.

Note: If you click the **Shut down** icon, you'll need to [re-enable Glimpse](Setting-up#enabling-glimpse) when you want to use it again.

###[Tabs](default-tabs)

Use the Ajax and History tabs, on the right of the panel, to change which HTTP request Glimpse is displaying information for. 

The tabs you see on the left depend on which Glimpse package you're using, and whether you've installed any plugins. [Default tabs](default-tabs) has documentation about which tabs that come with which packages by default. To find new tabs and plugins, see the [Extensions Gallery](Extensions-Gallery), or [Custom tabs](custom-tabs) if you want to start making your own. 

If a tab has the **?** icon on the top right of the Glimpse panel, you can click **?** to see documentation about that tab. If there's no icon, get in touch with the creator of the tab (via NuGet or GitHub) to ask for help or documentation.

// TODO: most used tabs

### The status bar

Glimpse displays diagnostics information for one HTTP request at a time. The status bar, on the top left of the Glimpse panel, shows:

* the URL of the request Glimpse is currently displaying
* the name of the client that made the request
* the name and version of the browser that made the request.

![Glimpse Status Bar](http://dillieodigital.files.wordpress.com/2013/07/glimpsestatusbars.png)

Use the Ajax and History tabs to change the HTTP request that Glimpse is displaying information for.
