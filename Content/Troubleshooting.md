# Troubleshooting #

Having a problem with Glimpse? Here are a few common troubleshooting tips.

The first step is to enable Glimpse's internal logging mechanism, as described in the Logging section of [Configuration](Configuration).

You can also debug Glimpse code by loading symbol files as described in [Debugging with SymbolSource](Debugging-with-SymbolSource)

---

## Problem: Glimpse icon does not appear ##

If the Glimpse log file contains the warning: 

    Unable to locate '</body>' with content encoding '{response encoding}'. Response may be compressed.

Than ensure that the page contains a closed body tag (`</body>`). In situations where HTML content is compressed, Glimpse will be unable to find the required closed body tag. In these cases, Glimpse requires additional configuration.

One possible scenario where HTML content is compressed is by using [IIS URL Compression](http://www.iis.net/configreference/system.webserver/urlcompression).  One way this can be enabled is from the following Web.config setting:

    <system.webServer>
      <urlCompression doDynamicCompression="true" dynamicCompressionBeforeCache="true" />
    </system.webServer>

In this case, to get glimpse working you would set the value of the `dynamicCompressionBeforeCache` attribute to `false`.

For projects using ASP.NET MVC, add the `GlimpseClient` HtmlHelper to the end of the view or layout:

    @Html.GlimpseClient()

For projects using ASP.NET WebForms, first register the Glimpse controls:

    <%@ Register TagPrefix="glimpse" Namespace="Glimpse.AspNet.Controls" Assembly="Glimpse.AspNet" %>

then add the `Client` control to the end of `.aspx` or `.master` file:

		<!-- page/master contents -->
        <glimpse:Client runat="server"/>
      </body>
    </html>

---

## Problem: Glimpse does not work on remote servers ##

To run Glimpse on a remote server (like a server in Windows Azure), disable the `LocalPolicy`:

	<glimpse defaultRuntimePolicy="On" endpointBaseUri="~/Glimpse.axd" >
		<runtimePolicies>
			<ignoredTypes>
				<add type="Glimpse.AspNet.Policy.LocalPolicy, Glimpse.AspNet"/>
			</ignoredTypes>
		</runtimePolicies>
	</glimpse>