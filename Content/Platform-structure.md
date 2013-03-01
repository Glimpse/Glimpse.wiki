_Not end user focused. Safe for last_

---

## On the Server
Glimpse plugins, either built into Glimpse, or provided by third parties or yourself run on the server and collect all server side information that will aid in debugging (i.e. application settings, routes, session variables, trace data, etc.)

Before the response is send, the Glimpse formats the data collected by the plugins in accordance with the Glimpse Protocol and serializes it as JSON

Depending on whether it is an Ajax request or not, the server embeds the JSON in an HTTP Header or in the content of the page.

## On the Client 
JavaScript on the clients picks up the JSON data sent by the server components and displays and dynamically renders a client side UI (similar to Firebug Lite) that lets you view this data.

Glimpse can be turned on or off by a series of different mechanistic, but at its core if the Glimpse cookie is present the server will provide the "debug" data - as a security measure, the request for debug data is "authenticated". Via the plugin model, this authentication check can have any logic that is required by the site to ensure that unauthorized users don't have access to sensitive debug data.

## Protocol
The Glimpse Protocol is the glue that brings the client and server together, but it's also responsible for helping make Glimpse extensible. The protocol is simply data that is serialized into a JavaScript object (JSON), where the structure of the output is intelligently interpreted.

For example if we have the following structure couldn't we make some assumption about how to display it, couldn't we say that this could be displayed as Key Value pair table:
```js
var simpleData = { 
        "Movie" : "Star Wars",
        "Genera/Theme" : "Science Fiction",
        "GlimpseOn" : "True"
    }
```

Or if we have the following, using the about logic couldn't we make some further assumptions. Couldn't we say that this looks like a table of data with multiple columns, where the first row is the table header and the first column is the key for that row:
```js
var complexData = [
        [ "Actor", "Character", "Gender", "Age" ],
        [ "Mark Hamill", "Luke Skywalker", "Male", "21" ],
        [ "James Earl Jones", "Darth Vader", "Male", "45", "quiet" ]
    ];
```

This may seem like very obvious but its these basic assumptions that make Glimpse possible and help provide a total disconnect between Server and Client, and what makes it possible for Glimpse to support multiple server platforms using the same Client.