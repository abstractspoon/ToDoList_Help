# Calendar Preferences Dialog

([Menu Bar > View > Activate View > Calendar](calendar-view) > Preferences)

![calendar-view-prefs-dialog](/ToDoList_Help/images/screenshots/calendar-view-prefs-dialog.png)

-----

### Description

Provides options to configure the [Calendar View](calendar-view).

-----

### Related Fields

**Hide parent tasks**  
Hides all parent tasks in the Calendar view.
* **Having the following tag**\ 
 Optionally, only hides parent tasks having the specified tag value.

**Show vertical mini calendar-bar**  
Displays the compact calendar bar on the left hand side of the Calendar view.
* **Heat-map scheme**\ 
 Choose a colour scheme for highlighting the number of dates occurring on any given day.

* **Heat-map attribute**\ 
 Choose the attribute for which the dates will be counted.

**Display future occurrences of recurring tasks**  
Displays future occurrences of recurring tasks in the Calendar View. These are calculated from whichever date the recurring task is recalculated. These are styled with a dotted border and are not editable.

**Dynamically reduce item heights to display more tasks**  
Reduces the height of tasks on days when the number of tasks would overflow the row height.

**Display tasks discontinuously between their 'Start' and 'Due' (or 'Completion') dates**  
Displays only the start, due or completion dates of a task whilst hiding the intervening period to allow a more compact vertical layout with less overflow.

* **Display active tasks on 'Today'**\ 
Displays incomplete tasks whose start/due dates are in the past/future respectively in the cell for 'Today'.

* **Display task 'Start' dates**\ 
 Shows a task's start date in the Calendar View.

* **Include 'Calculated Start' dates**\ 
 Optionally includes calculated start dates (see below) in the Calendar View.

* **Display task 'Due' dates**\ 
 Shows a task's due date in the Calendar View.

* **Include 'Calculated Due' dates**\ 
 Optionally includes calculated due dates (see below) in the Calendar View.

**Display completed tasks**  
Displays the dates of completed tasks in the Calendar View.

**Treat overdue tasks as being due 'Today'**  
Extends the due date for an overdue task to 'Today'.

**Show full date in each cell**  
Displays the full date rather than just the day number in the cell header.

**Show the 'Week Number' on the first day of the week**  
Displays the week number (eg. 'W12') in the header of the first cell of each row (week).

**Calculate missing 'Start' dates as:**  
Choose an option for synthesizing a task's start date where an explicit date has not been provided

* The task's 'Creation' date
* The task's 'Due' date
* The earlier of the task's 'Due' date and 'Today'

**Calculate missing 'Due' dates as:**  
Choose an option for synthesizing a task's due date where an explicit date has not been provided

* The task's 'Start' date
* The later of the task's 'Start' date and 'Today'

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)  
Opens this page.

**OK**  
Closes the dialog and updates the Calendar View.

**Cancel**  
Closes the dialog without taking any action.

-----

### See Also

[Calendar View](calendar-view)  
[Task Views](views)  
[View Menu](view-menu)
