# Custom Runtime Policy

Runtime policies are what dictate how Glimpse responds to any given HTTP request is controlled via a collection of `IRuntimePolicy` implementations.

## Runtime Policy Examples

The `Glimpse` and `Glimpse.AspNet` packages ship with several runtime policies (source available on [GitHub](https://github.com/Glimpse/Glimpse/)) that define the common behavior of Glimpse:

- `AjaxPolicy` disables Glimpse from making any changes to the HTTP response body for AJAX requests.
- `LocalPolicy` forces Glimpse to ignore requests from remote clients.
- `ContentTypePolicy`, `StatusCodePolicy` and `UriPolicy` each allow for a user turn Glimpse on and off based on a configurable white or black list of content types, status codes or URI regular expressions.

Policies can be [configured](Configuration) in `web.config`.

## Runtime Policy Stub

The `Glimpse.AspNet` NuGet package adds a stub `IRuntimePolicy` implementation to a user's web application. The stub file, once uncommented, looks like this:

	using Glimpse.AspNet.Extensions;
	using Glimpse.Core.Extensibility;

	namespace Users.Web.Application.Namespace
	{
		public class GlimpseSecurityPolicy:IRuntimePolicy
		{
			public RuntimePolicy Execute(IRuntimePolicyContext policyContext)
			{
				var httpContext = policyContext.GetHttpContext();

				if (!httpContext.User.IsInRole("Administrator"))
				    return RuntimePolicy.Off;

				return RuntimePolicy.On;
			}

			public RuntimeEvent ExecuteOn
			{
				get { return RuntimeEvent.EndRequest; }
			}
		}
	}

The stub shows an example of a policy that only allows Glimpse to run for users in the "Administrator" role. Role based security, as well as IP address and user agents, are common criteria for custom policy.

## Custom Runtime Policy

Glimpse allows for several runtime policies to be configured at any given time, but will only operate under the lowest policy returned by the collection.