Glimpse Heads-Up Display (HUD) - a mini dashboard that pulls out the most important details about a request and displays it right in the bottom of your page. 

![HUD Intro](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_intro.png)

[See launch video of HUD in action](https://www.youtube.com/watch?v=iJ9aW8Un7q4)

## Overview

Traditionally, when you are working on a project, you don’t notice problems in your system until you have finished development and moved onto another task. Additionally, it has been a challenge to know that what you have just developed is acting the way you expect it to operate – i.e. which action and controller did I just hit? HUD changes this. HUD provides you with the information you need, all time time, without the need for you to go and seek it. HUD is the notification center for your application’s pulse and shows you what is happening as its is happening.

![HUD Detail](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_Detail.png)

## Breakdown

HUD is broken down into 3 main sections. This is designed to try and follow the flow of how your request is handled during its lifecycle.

### HTTP

This is everything to do with the request. Here we break it down into a few key points:

![HUD HTTP](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_HTTP.png)

 - **Request:** Total request time from click to DOM ready
 - **Wire:** Total time on the network – including DNS lookup, sending of request, receiving response.
 - **Server:** Total time on the server
 - **Client:** Total time once client kicks in to dom ready
 
Beyond this, the popup provides a few additional pieces of of information:

![HUD HTTP Popup](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_HTTP_Pop.png)

 - **Graph:** Shows the relative time that each part of the request takes
 - **Host:** Server that responded to the request.
 - **Server:** Principle that is currently logged in for this session

### HOST

Once the request hits the server, the Host section shows the key points. This aims to merge the most important data points on the server in a meaningful, related way. The best example of this is the contextual linking of SQL queries to the actions that caused these events to occur. The breakdown is:

![HUD Host](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_Host.png)

 - **Action:** How long root Action took to execute
 - **View:** How long root View took to render
 - **Controller/Action:** Name of the root Controller and Action
 - **DB Queries:** Total query duration and number of all SQL queries

Beyond this, the popup provides a few additional pieces of of information:

![HUD Host Popup](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_Host_Pop.png)

 - **Server:** Total time on the server
 - **DB Connections:** Total query duration and number of all SQL queries

Above and beyond this, we show a listing of the core events that occur on the server:

 - **Category:** The type of event that was recorded
 - **Description:** Generally the name of the event i.e. Controller and action that caused the event
 - **Duration:** Total time the event took to execute, less the time of any direction child events shown
 - **From start:** How far into the request did the event occur

In this listing we also show any SQL queries that belong to a given event and the ability to show any trivial events that occur.

### AJAX

Lastly, is the AJAX section, which shows high-level details of any requests that your page makes. Without opening any other tool, you will instantly know when a request is made. You will also know if any errors occurred in processing the request. This is the breakdown:

![HUD Ajax](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_Ajax.png)

 - **Count:** Total Ajax requests detected on this page
 - **Details:** Last **2** requests that have occurred

In addition to this, the popup shows the last **6** requests to have occurred as well as a few additional pieces of of information:

![HUD Ajax Popup](//raw.github.com/wiki/Glimpse/Glimpse/images/HUD_Ajax_Pop.png)

 - **URI:** URI that the request used to make the request
 - **Duration:** Time from when the request left the browser to when the response was received
 - **Size:** Response payload size
 - **Method:** Type that the request made
 - **Status:** Status code that the response object has*
 - **Content Type:** Type that was received
 - **Time:** Time that the request was made

*Note, in some caching scenarios, the browser passes a 200 response to the JS object even though the browser received a 304 from the browser.