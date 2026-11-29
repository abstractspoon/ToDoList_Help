# Attribute Calculation Preferences

([Menu Bar > Tools > Preferences](preferences-dialog) > Tasks > Attribute Calculations)

-----

### Description

Configures various task attribute calculations offered by the core application.

**Note**: The use of the word 'Calculation' here should not be confused with the 'Custom Attributes > Calculation' data type. They are wholly distinct concepts.

Note; Calculated values are typically rendered in a lighter colour to distinguish them from user-assigned data values.

**Note**: Enabling some of these preferences will disable the corresponding 'Attribute Editor' fields and show a 'Calculated' tooltip.

-----

## All Fields

![task-attrib-calcs-prefs](/ToDoList_Help/images/screenshots/task-attrib-calcs-prefs.png)

**Include 'Task Reference' values in calculations**  
Whether or not a calculation (eg. Parent cost) should include the values of subtasks which are also references.

**Note**: It's possible for tasks to contain references to themselves as subtasks, in which case such contributions would always be omitted.

**Display a task's 'Last Modified' date as the latest of its and all its subtasks' last modified dates**  
No further explanation required.

**Display a task as 'Flagged' if any of its subtasks are flagged**  
Specifies that subtasks of 'flagged' parents should also appear flagged in the 'Flag' column.

**Treat subtasks of 'Locked' tasks as also being locked**  
Specifies that subtasks of 'locked' parents should also be treated as if they were locked.

**After completing a task, set its 'Status' to:**  
Updates a task's 'Status' to the specified text when it is set to 'Complete'.

* **Synchronise a task's 'Completion' to changes in its 'Status'**\ 
 Sets a task to 'Complete' when its 'Status' is changed to the specified text.

**Treat due tasks as having the highest priority**  
Sorts and displays overdue tasks as if they had a 'Priority' greater than 10.

**Treat completed tasks as having the lowest priority/risk**  
Sorts and displays completed tasks as if they had a 'Priority' less than 0.

**Treat tasks whose subtasks are all completed as also being 'Completed'**  
Sorts and displays an incomplete parent task as completed when all of its subtasks have been completed.

**Display a task's '% Completion' as being equal to its 'Time Spent' divided by its 'Time Estimate'**  
No further explanation required.

**Display a parent task's '% Completion' as being the average of all its subtasks' % completions**  
No further explanation required.

* **Include completed tasks in this calculation**\ 
 No further explanation is required.  
* **Weight % completion by number of subtasks**\ 
 Treats subtasks which themselves have many subtasks as having a greater effect on the calculation.

**Take a task's '% Completion' into account when calculating time estimates**  
Applys a weighting to a subtask's 'Time Estimate' proportional to the percentage of the subtask still to be completed.

**Display a task's priority/risk as being the highest of its and all its subtasks' priorities/risks**  
No further explanation required.

* **Include completed tasks in this assessment**\ 
 Whether or not completed subtasks should be included in this calculation.

**Keep a task's time estimate synchronised with its start and due dates (and vice versa)**  
Auto-calculates a task's 'Time Estimate' as 'Due Date - Start Date' whenever either of those dates changes.  

Also recalculate a task's 'Due Date' as 'Start Date' + 'Time Estimate' whenever the 'Time Estimate' changes.

**Automatically adjust a task's start and due dates when its dependency's dates changes**  
Propagates date changes to dependent tasks.

**Treat tasks without a due date as being due 'Today' or on the 'Start' date whichever is later**  
No further explanation required.

**Period defining 'Recently Modified' tasks**  
Specifies the period of time within which the 'Task Tree' and 'List View' will show a '*' in the 'Recently Modified' column for that task.

**Calculate a task's 'Remaining Time' as:**  
No further explanation required.
* **Due date - Current date**  
* **Time estimate - Time spent**  
* **Time estimate x (1 - % Completion)**  

**Display a task's 'Due' date as:**  
Specifies how to to sort and display the 'Due Date' of parent tasks.
* **The earliest of its due date and all its subtasks' due dates**
* **The latest of its due date and all its subtasks' due dates**
* **Its assigned date**

**Display a task's 'Start' date as:**  
Specifies how to to sort and display the 'Start Date' of parent tasks.

* **The earliest of its start date and all its subtasks' start dates**
* **The latest of its start date and all its subtasks' start dates**
* **Its assigned date**

-----

### See Also

[Preferences Dialog](preferences-dialog)  
[Tools Menu](tools-menu)  
[Application Toolbar](ui-toolbar)
