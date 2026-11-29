# Recurrence Options Dialog

([Menu Bar > Edit > Other Task Attributes](edit-other-attrib-menu) > Edit Task Recurrence).

![recurring-dialog](/ToDoList_Help/images/screenshots/recurring-dialog.png)

-----

### Description

Defines recurring patterns for tasks, similar to Microsoft Outlook.

The default is for a task to occur only once ie. No repetition.

-----

### Occurs Daily Fields

![recurring-daily-dialog](/ToDoList_Help/images/screenshots/recurring-daily-dialog.png)

**Every** `<interval>` **days**  
Task repeats after the specified interval in days.

**Every** `<interval>` **weekdays**  
Task repeats after the specified interval in weekdays. ie. The task skips over 'weekend' days as defined in the Preferences.

**Every weekday**  
Task repeats every weekday as defined in the Preferences. This is equivalent to "Every 1 weekdays".

-----

### Occurs Weekly Fields

![recurring-weekly-dialog](/ToDoList_Help/images/screenshots/recurring-weekly-dialog.png)

**Every** `<interval>` **weeks**  
Task repeats after the specified interval in days.

**Every** `<interval>` **weeks on** `<days of week>`  
Task repeats on the specified days of the week, after the specified interval in weeks.

-----

### Occurs Monthly Fields

![recurring-monthly-dialog](/ToDoList_Help/images/screenshots/recurring-monthly-dialog.png)

**Every** `<interval>` **months**  
Task repeats after the specified interval in months.

**Day** `<1-31>` **of every** `<interval>` **months**  
Task repeats on the specified day of the month, after the specified interval in months.

**The** `<first/second/third/fourth/fifth> <Monday-Sunday>` **of every** `<interval>` **months**  
Task repeats on the specified day of the week, after the specified interval in months.

-----

### Occurs Yearly Fields

![recurring-yearly-dialog](/ToDoList_Help/images/screenshots/recurring-yearly-dialog.png)

**Every** `<interval>` **years**  
Task repeats after the specified interval in years.

**Every** `<January-December> <1-31>`  
Task repeats on the specified day of the year, every year.

**The** `<first/second/third/fourth/fifth> <Monday-Sunday>` **of** `<January-December>`  
Task repeats on the specified day of the week, of the specified month of the year, every year.

-----

### Common Fields

**End after** `<interval>` **occurrences**  
Task stops repeating after the specified number of completions.

**Calculate next occurrence**  

* **From Due Date**\ 
 <WRAP>The task's new due date is calculated from its old due date regardless of when the task is actually completed.

ie. Whether you complete the task early, late, or on-time, the next occurrence will always be the same.</WRAP>

* **From Completion Date**\ 
 <WRAP>The task's new due date is calculated from its completion date.

eg. You had scheduled a monthly task to get a haircut but you were 2 weeks late on one occasion.
Your following haircut would be scheduled a month from the date you actually received your haircut, not from the date you were scheduled to get it.</WRAP>

* **From Start Date**\ 
 The task's new due date is calculated from its current start date.

**When I complete this task**  

* **Reuse the existing task**\ 
 <WRAP>
This is the default. The existing task is reverted to an incomplete state:  
* Completion date is cleared
* Time Spent is cleared
* Percentage Completion is cleared
* Status is set to its default state
* Comments are cleared if **Preserve Comments** is not set\ 
  

**Note**: If the task is a parent then its subtasks are also reverted to an incomplete state.</WRAP>

* **Create a new task**\ 
 <WRAP>
A copy of the completed task is inserted below the existing task and is initialised to an incomplete state as above.

If the task contains subtasks then these are also copied and initialised to an incomplete state.

Furthermore, any tasks which were dependent on the 'old' task are updated to reference the newly created task.</WRAP>

* **Ask me what to do**\ 
 <WRAP>Choose to be prompted each time you complete this task:  
![recurring-ask-me-dialog](/ToDoList_Help/images/screenshots/recurring-ask-me-dialog.png)</WRAP>

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)  
Opens this page.

**OK**  
Closes the dialog and updates the selected tasks' recurrence.

**Cancel**  
Closes the dialog without taking any action.

-----

### See Also

[Recurring (Repeating) Tasks](recurrence)  
[Edit Menu](edit-menu)  
[Edit > Other Task Attributes Menu](edit-other-attrib-menu)
