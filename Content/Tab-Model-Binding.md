_Just a lite scrubing. Ensure consistency_

---

The Binding tab helps show you how the ASP.NET MVC model binding functionality creating objects and gathering information from the http request.

## Layout

[Image - Screenshot: Bindings Tab]
Scenario: In this case we have attempted to submit a login form which has failed to authenticate. Despite this we can still see how the DefaultModelBinder has pulled out the data from the Post and URL and mapped them to our model.

1.     **Ordinal**: Order in which the MVC Model Binding infrastructure attempted to bind the available data
1.     **Model Binder**: Model Binder that was used in a given scenario
1.     **Property/Parameter**: Name of the thing that the Binder was trying to bind
1.     **Type**: Type of the thing that the Binder was trying to bind
1.     **Attempted Value Providers**: Providers that the Binder attempted to use to get a given value (and whether it was successful)
1.     **Attempted Value**: The actual value that the provider has to work with (post type conversation, etc.)
1.     **Culture**: The culture that was used to parse the raw value
1.     **Raw Value**: The raw value that the provider has to work with (pre type conversation, etc.)

## Frequently Asked Questions

1. **What do the highlighted rows signify?**

    They represent matches that the model binder was able to successful make with the help of an associated model binder.

1. **Why do some rows appear grayed out?**

    Grayed out rows represent property bindings on complex objects.

1. **Why does my main model (in the screen shot above the first row) not show any matches?**

    As the model in this case is a complex object, no one value in the data sent by the client mapped directly to the model. But the through convention and other methods the model binder is able to understand that it is dealing with a complex object and drill down on the properties (as seen in the above screen shot).

1. **What is the difference between Attempted Value and Raw Value?**

    Attempted Value is the value that the binder will attempt to use after type conversions, etc. Raw value is the value prior to this occurring.

1. **Why can't I see my bindings after I successfully full out a form?**

    As Glimpse shows you the data associated with the last request (whether that be a Post or Get), you may not see binding information in [Post/Redirect/Get] scenarios - As the binding Information is associated with the original Post but then the following Get is what Glimpse will show. In the near future (hopefully release 0.84-0.85 timeframe) we will make this experience better. In the mean time you can use the Remote tab to pull out the original Post request.

