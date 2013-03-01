_Return to this after completing content focused on end users_

---

## Platform Authors
Glimpse has the required abstractions which means that is not tied to any one platform. This means that as a framework that doesn't run on under System.Web, to get Glimpse running, all you need to do is implement several different providers to get Glimpse running on your platform.

[[Read more...|Platform Specification]]

## Endpoints
The relationship between the client and server is facilitated by the client being able to depend on the server providing a fixed set of Resource Endpoints. These endpoints server not only content assets like images, scripts, etc but there is a Data Endpoint that's sole purpose is to provide the client with the request data it needs to operate. 

  * [[Resource|Resource Endpoints]] (draft)
  * [[Data|Data Endpoint]] (draft)

## Schema
Part of what makes Glimpse simple for Plugin authors to get their data rendering in Glimpse, is the simplicity of the Glimpse Schema. This Schema is very logical and easy to follow. By default, it will render a table of results that looks how the data is structured in Json. For the actual specification please see the below.

  * [[Simple|Simple Layout]] (draft)
  * [[Structured|Structured Layout]] (draft)

## Update Notification
Supports the client's ability to check if new updates are available for any of its plugins. 

  * [[Notification|Update Notification]] (draft)