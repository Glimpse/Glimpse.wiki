_Just a lite scrubing. Ensure consistency_

---

The Request tab shows very basic HTTP request information. Client-side web debuggers (such as FireBug) often show very similar data.

## Layout
[IMAGE - Screen shot]

1. Key: The key column shows the name of a property from System.Web.HttpRequest
1. Value: The value for the given property as seen by the server. Collections are rendered as inline tables with appropriate values. Null values are displayed as "--".

## Did you know

* **Difference between what the client sent vs. what the server received**: The difference between client-side web debuggers and Glimpse is that Glimpse shows you what the server received, while other tools show you what the client sent. 

Use this tab to understand the values your server is receiving and to identify any changes made to the request. (By middle man servers such as a misbehaving proxy.)