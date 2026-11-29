# Graphs Task View

![under-construction-common](page>includes/under-construction-common)

([Menu Bar > View](view-menu) > Activate View > Graphs)

![burndown-view](/ToDoList_Help/images/screenshots/burndown-view.png)

-----

### Description

Visualises task attribute values using a variety of familar graph types.

Does not support:
* Editing task attributes, directly or indirectly.
* Changing the task hierarchy.

-----

### Toolbar

![burndown-view-bar-parts](/ToDoList_Help/images/screenshots/burndown-view-bar-parts.png)  

1. Specifies the graph to display. See [Active Graph](#active_graph) below for more information.
2. Specifies an option to enhance/style the active graph.<WRAP>
| Time Series             | 7 Day Rolling Average   | Displays a dotted line representing an average of the previous 7 days at every data point.         |
|  --- | --- | --- |
|                         | 30 Day Rolling Average  | Displays a dotted line representing an average of the previous 30 days at every data point.        |
|                         | 90 Day Rolling Average  | Displays a dotted line representing an average of the previous 90 days at every data point.        |
|                         | Line of Best Fit        | Displays a dotted line representing a best fit line through the data.                              |
|                         |                         |                                                                                                    |
| Frequency Distribution  | Bar Style               | Displays data as a vertical bar chart.                                                           |
|                         | Doughnut Style          | Displays data as a pie chart but with a blank centre.  |
|                         | Line Style              | Displays data as a filled line graph.                                          |
|                         | Pie Style               | Displays data as a pie chart.                          |
</WRAP>
1. Opens the [Graphs Preferences Dialog](burndown-view-prefs-dialog).
2. Opens this page.
3. Restricts the data range by dragging the end markers. If the range has been reduced, the highlighted portion can be dragged to move the entire range. Double-clicking the highlighted part will reset the range.

-----

### Active Graph

The following graphs are available:

**Time Series**\ 
 Plots task attributes against time as layered [area charts](https://en.wikipedia.org/wiki/Area_chart).

* **Days Remaining**\ 
 Plots 'Expected Days Remaining' based on 'Task Duration', together with 'Actual Days Remaining' between 'Start Date' and 'Today'.  

* **Estimate/Spent Days**\ 
 Plots the expected time spent based on 'Time Estimate' values against actual 'Time Spent'.  

* **Incomplete Tasks**\ 
 TODO  

* **Started/Completed Tasks**\ 
 TODO  

**Frequency Distribution**\ 
 Plots task attributes by frequency of occurrence.

* **Allocated By Frequency**\ 
 Plots the number of tasks having the same 'Allocated By' value  

* **Allocated To Frequency**\ 
 Plots the number of tasks having the same 'Allocated To' value(s)  

* **Category Frequency**\ 
 Plots the number of tasks having the same 'Category' value(s)  

* **Priority Frequency**\ 
 Plots the number of tasks having the same 'Priority' value  

* **Risk Frequency**\ 
 Plots the number of tasks having the same 'Risk' value  

* **Status Frequency**\ 
 Plots the number of tasks having the same 'Status' value  

* **Tags Frequency**\ 
 Plots the number of tasks having the same 'Tags' value(s)  

* **Version Frequency**\ 
 Plots the number of tasks having the same 'Allocated By' value  

**Min Max**\ 
 Displays each task as a vertical bar, whose ends are two related attribute values.

* **Due/Completion Dates**\ 
 Displays 'Completion > Due' in a different colour to 'Completion <= Due'.

* **Estimated/Spent Days**\ 
 Displays 'Spent > Estimate' in a different colour to 'Spent <= Estimate'.

-----

### See Also

[Graphs Preferences Dialog](burndown-view-prefs-dialog)  

[Task Views](views)  
[View Menu](view-menu)
