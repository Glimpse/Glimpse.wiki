_Just a lite scrubing. Ensure consistency_

---

When creating Glimpse, we realized that as a side effect of the inspection being done, a lot of timing information is available to be collected. The Timeline plugin aims to make this data avaiable in one central soure.

## Primary Layout

[Image - timeline tab screenshot]

* **Categories**: The categories which the various events are grouped into.
* **Summary Section**: Shows the aggregate view of all the events, grouped by Category
* **Events**: Timing information associated with a given event
* **Timing**: Shows the start, stop and duration of an event, and if applicable, time less children

## Functionality

* **Category Checkbox**: Events belonging to a given category can be hidden by hovering over the category and selecting the checkbox.
* **Slide Handles**: Allows you to zoom into a given part of the timeline
* **Hovering**: Allows you to hover over the an event and see any additional info
* **Switch View**: Timeline has an alternative view shown below

## Alternate Layout

[Image - timeline tab screenshot]

* **Title**: Describes the name of the event followed by any relevent details
* **Category**: What type of event we have
* **Timing**: Visually where does the event fall
* **Start Point**: Starting time of the event
* **Duration**: How long the event took to evecute
* **w/out Children**: Duration less the amount of time any direct children took to execute

## Frequently Asked Questions

* **I want to add my own data to the Timeline?**

  As part of the timeline, we have developed an API which lets you add any data you wish. This data can either be a duration event or a moment in time event. Here we show an example of each:

```
    //For duration events
    using (GlimpseTimer.Start("Event Name", "Event Category", "Description"))
    {
    //...
    }

    //For snapshot events
    GlimpseTimer.Moment("Event Name", "Event Category", "Description");
```
