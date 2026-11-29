# View Menu

([Menubar](ui-menubar))

![view-menu](/ToDoList_Help/images/screenshots/view-menu.png)

-----

### Description

Provides commands for configuring the visibility and positions of user-interface elements.

-----

### Menu Commands

**Show Project Name Field**  
Displays the edit control for editing the Project title

-----

**Maximize Task View**  
Hides all editing controls (including the comments field) except for the Project Name field and active Task View.

**Note**: You can choose to have the comments field always visible via the preferences.

**Maximize Comments**  
Hides all editing controls (including the active Task View) except for the Project Name field and Task Comments.

**Unmaximize**  
Reverts any 'Maximise' commands currently in effect.

-----

**Set Focus**  
![view-set-focus-submenu](/ToDoList_Help/images/screenshots/view-set-focus-submenu.png)  

* **Task View**\ 
 Moves the keyboard focus to the active task view (if visible).

* **Task Comments**\ 
 Moves the keyboard focus to the Task Comments (if visible).

* **Task Attributes**\ 
 Moves the keyboard focus to the Attribute Editor (if visible).

* **Project Name**\ 
 Moves the keyboard focus to the Project Name field (if visible).

* **Filter Bar**\ 
 Moves the keyboard focus to the first field in the Filter Bar (if visible).

-----

**Next Task View**  
Activates the next task Task View in the order shown in the Task View Tab Bar. When the last tab is reached, activation returns to the the Task Tree.

**Activate Task View**  
Displays a list of available task views for activation.  
![view-activate-view-submenu](/ToDoList_Help/images/screenshots/view-activate-view-submenu.png)  
![task-views-common](page>includes/task-views-common)

**Task View Visibility**  
Enables selected task views to be hidden.  
![view-task-view-vis-submenu](/ToDoList_Help/images/screenshots/view-task-view-vis-submenu.png)  
![task-views-common](page>includes/task-views-common)

-----

**Task View Font**  
![view-task-font-submenu](/ToDoList_Help/images/screenshots/view-task-font-submenu.png)  

* **Increment Font Size**\ 
 Increases the size of the font by 1 point and updates the Preferences.

* **Decrement Font Size**\ 
 Decreases the size of the font  by 1 point and updates the Preferences.

* **Restore Default Font Size**\ 
 Restores the original point size (8) for the font and updates the Preferences

-----

**Previous Tasklist**  
Activates the previous tasklist in the order shown in the Tasklist Tab Bar.

**Next Tasklist**  
Activates the next tasklist in the order shown in the Tasklist Tab Bar.

-----

**Expand / Collapse**  
![view-expand-collapse-submenu](/ToDoList_Help/images/screenshots/view-expand-collapse-submenu.png)

* **All Tasks**\ 
 Expands or collapses all tasks in the Task Tree.

* **Selected Tasks**\ 
 Expands or collapses only the selected task(s) in the Task Tree.

* **Due Tasks**\ 
 Expands or collapses all due (and overdue) tasks in the Task Tree.

* **Started Tasks**\ 
 Expands or collapses all tasks with a start date on or earlier than 'today' in the Task Tree.

-----

**Toggle Task Expanded State**  
Alternately expands or collapses the currently selected task(s).

**Toggle All Tasks Expanded State**  
Alternately expands or collapses all tasks.

-----

**Task Attribute Visibility...**  
Displays the [Task Attribute Visibility Dialog](attribute-visibility-dialog).

**Custom Task Attributes...**  
Displays the [Custom Task Attributes Dialog](custom-task-attributes-dialog).

-----

**Resize Attribute Columns to Fit**  
Recalculates the widths of every visible column to precisely fit its contents.

-----

**Filter...**  
Displays the [Filter Tasks Dialog](filter-tasks-dialog) which is simply an alternative to using the filter bar if, for instance, you have the filter bar hidden to save screen real estate.

**Clear Filter**  
Clears the filter for the active tasklist so that all tasks are displayed.

**Toggle Filter**  
Toggles the current filter on and off, if you need to quickly see tasks that are not part of your current filter.

**Refresh Filter**  
Updates the filter on the active tasklist. Useful if you have made a change to the tasklist which would be reflected by the current filter.

**Note**: this action is only necessary if you have turned off automatic re-filtering in the preferences.

**Activate Filter**  
Displays a list of available filters for activation.  
![view-activate-filter-submenu](/ToDoList_Help/images/screenshots/view-activate-filter-submenu.png)  
-----

**Show Time Tracker**  
Displays the [Time Tracker](time-track-dialog) window and brings it to the foreground.

**Show Reminder Notification Window**  
Displays the [Task Reminders](show-reminder-dialog) window and brings it to the foreground.

-----

**Bar Visibility**  
Allows the visibility of any (or all) of the 'bars' (except the Menu Bar) to be toggled.
![view-bar-vis-submenu](/ToDoList_Help/images/screenshots/view-bar-vis-submenu.png)

* **Show All**\ 
 Shows all the bars.

* **Hide All**\ 
 Hides all the bars.

-----

### See Also

[Task Attribute Visibility Dialog](attribute-visibility-dialog)  
[Custom Attributes](custom-attributes)  
[Custom Task Attributes Dialog](custom-task-attributes-dialog)  
[Filter Bar](filter-bar)  
[Tasklist Tab Bar](ui-tasklist-bar)  
[Task View Tab Bar]()  
[Main Toolbar](ui-toolbar)  
[Custom Toolbar](ui-custom-toolbar)  
[Status Bar](ui-statusbar)
