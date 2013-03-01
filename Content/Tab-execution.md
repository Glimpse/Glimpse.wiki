_Just a lite scrubing. Ensure consistency_

---

The Execution tab shows the execution pipeline that was run to build the current page. The items one would typically see in this list are Actions, Filters and ActionResults. Its important to note that Child actions are also shown in this context.

## Layout

[Image - Execution tab example]

1. **Key**: Indicates which grouping the listed execution details belong to
1. **Value**: The breakdown for the given key. Some values require additional explanation:

### ExecutedMethods:

This shows the methods that make up the execution pipeline for your request. This can be important as many factors can influence the items that make up this pipeline.

 * **Ordinal**: Indicates where in the execution pipeline this method occurred
 * **Child**: Whether this method was executed in the context of a child request
 * **Category**: The Category/type of the filter. Valid values include: Authorization, Action, Response, Exception
 * **Type**: Type that the executed method belongs to
 * **Method**: The name of the method executed
 * **Time Elapsed**: The amount of time it took to execute the method
 * **Order**: The order that has been defined that a filter should be executed
 * **Scope**: Scope is a third level sorting mechanism used by ASP.NET MVC to process filters in order. Scopes are executed in the following order:
  * First
  * Global
  * Controller
  * Action
  * Last
 * **Details**: Additional properties that may help to identify the instance of the given type

### UnExecutedMethods:

This shows the methods that didn't run in the execution pipeline. This can be used to help you identify filters that you might have expected to run but didn't.
 * Details are the same as the above

## Did you know

* **Understanding filter execution order can be difficult:** There is a complex series of rules to determine filter execution order, and these rules have changed between versions of MVC. Glimpse will always show you the actual order of execution, but if you want a deeper understanding you can read the MSDN filters article.
* **That keeping an eye on your Time Elapsed can make a big difference:** This may be obvious but by showing the Time Elapsed we can give you an indication as to where a given request is spending its time.

