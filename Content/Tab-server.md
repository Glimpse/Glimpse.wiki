_Just a lite scrubing. Ensure consistency_

---

The Server tab shows all web server variables available for the request.

## Layout
[IMAGE - Screen shot]

1. Key: The key column shows the name of a variable from from the web server. Microsoft has full details of each variable from IIS on MSDN
1. Value: The value for the given variable.

## Frequently Asked Questions
* **Why would I want to see things like HTTP_COOKIE, I can see my cookies in FireBug?**
    * Its important to remember that the data that you see in FireBug (or other such tools) in only a client perspective of the data that was sent. In some cases what the server actual receives can be very different. In some cases, proxies can adjust such values making some issues very difficult to diagnose. Glimpse shows these values to make these cases much easier to debug.