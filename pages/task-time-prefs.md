# Time Tracking and Time Periods Preferences

([Menu Bar > Tools > Preferences](tools-menu) > Tasks)

-----

### Description

Configures [Time Tracking](time-tracking), and defines the **Working Day/Week** for display purposes and calculations involving **Weekdays**.

-----

### Time Tracking

![time-track-prefs](/ToDoList_Help/images/screenshots/time-track-prefs.png)

Time tracking is a simple device that lets you start and stop a 'clock' whenever you are working on a task and then have the elapsed time added to the 'Time Spent' attribute.

**Show the Time-Tracker window whenever a task's time is tracked**  
Brings the [Time Tracker](time-track-dialog) window to the foreground whenever time tracking is started.

**Continue time-tracking a task even when**

* **the task is not selected**\ 
 Untick this option if you want time tracking to stop when the tracked task loses its selection.
* **the tasklist containing the task is not active**\ 
 Untick this option if you want time tracking to stop when you switch away from the tasklist containing the tracked task.
* **a screensaver is running or the desktop is locked**\ 
 Untick this option if you want time tracking to stop when you lock your desktop (Windows Key + L) or when a screensaver is running ie You go to a meeting relating to the tracked task.
* **the computer is hibernated or in stand-by**\ 
 Untick this option if you want time tracking to stop when you hibernate your computer or put it into stand-by.

**Tracking a new task should stop tracking of tasks in all other open tasklists**  
This option ensures that there is only ever one task being tracked at any one time.

**Log tracked time**  
For each start/stop sequence this option saves information about the sequence to a .csv file, the idea being that at a later date (weekly or monthly) you can load this into Excel (or Open Office) and generate a report from each entry.

* **Log each task to a separate file**\ 
 By default all start/stop sequences for each tasklist are stored in the same .csv file. This option allows each task to be stored separately.

* **Display confirmation dialog for each period logged**\ 
 Displays the [Add Time to Task Log File Dialog](log-task-time-dialog) prior to updating the log file.

**Allow time tracking on parent tasks**\ 
 By default, a parent task's time spent is simply the accumulated time spent of all its subtasks. As a result (by default) the attribute field of a parent task is disabled and time tracking is disabled. This option allows time tracking on parent tasks and also allows manual times to be added to parent tasks.

**When time-tracking remind me every 'n' minutes**  
Displays a notification after the [Time Tracker](time-track-dialog) has been running for the specified amount of time.
* **Play this sound**\ 
 Plays the specified sound file at the same time.

* **And then stop the timer**\ 
 Automatically stops the timer at the same time.

-----

### Time Periods

![time-period-prefs](/ToDoList_Help/images/screenshots/time-period-prefs.png)

**Working Day**  
* **Duration 'n' hours**\ 
 Specifies the length of the working day.

* **Beginning at**\ 
 Specifies the start of the working day. The end time is automatically calculated.

* **Lunch Break (add to duration)**\ 
 Specifies an optional period to allow for lunch. The end time is also automatically adjusted.

**Working Week**  

* **The following days represent the weekend**\ 
 Tick each of the days that should **not** be treated as a weekday for display and calculation purposes.

-----

### See Also

[Tracking Task Time](time-tracking)  
[Time Tracker Dialog](time-track-dialog)  
[Logged Time View](logged-time-view)  
[Add Time to Task Log File Dialog](log-task-time-dialog)  
[Preferences Dialog](preferences-dialog)  
[Tools Menu](tools-menu)  
[Application Toolbar](ui-toolbar)
