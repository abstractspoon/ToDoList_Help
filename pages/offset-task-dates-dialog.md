# Offset Task Dates Dialog

([Menu Bar > Edit > Other Task Attributes](edit-other-attrib-menu) > Offset Task Dates)

![offset-task-dates-dialog](/ToDoList_Help/images/screenshots/offset-task-dates-dialog.png)

-----

### Description

Offsets one or more types of the the selected tasks' dates.

The following date types are supported:
* Start
* Due
* Completion
* Reminder

-----

### Related Fields

**Offset**  
Specifies which date types to offset.

* Start Date
* Due Date
* Completion Date
* Reminder
* (zero or more [Custom Date Attributes](custom-attributes#date))

**Direction**  
Specifies the direction in which the dates will be offset.

**By**  
Specifies the amount, and in what units, by which each date will be offset.

**Offset subtask dates by same amount**  
Also offsets all other **unselected** subtasks' dates.

* **Including 'Reference' subtasks**\ 
 Also offsets such subtasks which are [Task References](reference-tasks).

**Apply offset from**  
Specifies a user-defined date from which to offset the dates, rather than offsetting from the task's existing date value.

**Preserve 'end of month' dates**  
Ensures that dates currently falling on the last day of the month will also fall on the last day of the month after offsetting. Disabled unless offsetting by 'Month' or 'Year'.

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)  
Opens this page.

**OK**  
Closes the dialog and modifies the selected tasks' dates.

**Cancel**  
Closes the dialog without taking any action.

-----

### See Also

[Edit Menu > Other Task Attributes](edit-other-attrib-menu)  
[Edit Menu](edit-menu)
