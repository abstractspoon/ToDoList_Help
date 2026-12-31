# Font and Colour Preferences

([Menu Bar > Tools Menu > Preferences](tools-menu) > User Interface)

-----

### Description

Provides options for configuring colours and fonts used in displaying tasks and their attributes in all [Task Views](views).

-----

### General

![ui-fonts-colours-prefs](/ToDoList_Help/images/screenshots/ui-fonts-colours-prefs.png)

**Tasklist font**\
Specifies the font to use for displaying tasks in [Task Views](views).

* **Use same font for 'Comments'**\
Also Uses the specified task font for the [Task Comments](task-comments).

* **Use same font for 'Task Reminders'**\
Also uses the specified task font for the [Reminder Notification Window](show-reminder-dialog).

* **Use same font for 'Find Tasks Results'**\
Also uses the specified task font for the [Find Tasks Dialog](find-tasks-dialog#results) Results pane.

**Comments font**\
Specifies the default font to use for displaying [Task Comments](task-comments). This can be overridden in those Comments types which support customising text font attributes.

> **Note**\
> This option is disabled if 'Use same font for 'Comments' is selected.

**Colour 'Priority' column**\
By default, the priority column is a grayscale box ranging between very light gray (lowest priority) to black (highest priority). If you would prefer colours then you can specify them here.

* **Individual**\
If you find adjacent gradient shades too difficult to tell apart then you can alternatively specify each priority level as a distinct colour.

* **Gradient**\
Simply specify the 'low' and 'high' colours and let ToDoList do the rest.

* **Use HSL to calculated intermediate colours**\
Without going into a deep explanation of HSL (Hue-Stauration-Luminance), basically it allows perceptual color relationships to be described more accurately than RGB. It also prevents the production of 'grays' when blending between two colours.

* **Scheme**\
Specifies a pre-defined colour scheme to use. Schemes with few colours may use the same colour for adjacent Priority values.

**Show Gridlines**\
Select this option to gridlines seperating each task row and each attribute column to make scanning across many columns and rows easier.

> **Note**\
> If you use light grey as your normal window background colour then you might find the default gridline colour indistinguishable from the background. Change it here if you need to.

**Alternate line colour**\
Specify a background colour for alternate task rows to assist in scanning across columns.

**Group header background colour**\
Specifies a background colour to be used for 'Group Headers' in those Task Views which support grouping.

-----

### Task Colouring

These options allow you to colour the task text (or background) in a number of different ways.

![ui-fonts-colours-task-prefs](/ToDoList_Help/images/screenshots/ui-fonts-colours-task-prefs.png)

**Use a task's colour for its title background**\
By default, colouring is applied to the task's text foreground colour only. Selecting this option will instead apply colouring to the task's background colour which will give the coloured tasks greater emphasis.

> **Note**\
> Tasks whose text colour is the default Windows text colour (usually black) because no colouring applies will remain unaffected. However, tasks whose text colour has been explicitly set to black ([Menu Bar > Edit > Other Task Attributes](edit-other-attrib-menu) > Set Task Colour) will be affected.

**Colour task titles by:**\
This option allows you to choose an attribute to colour by and then provide a set of values with corresponding colours.

* **Set**\
After typing a new value click this button to assign a colour to the value

* **Populate**\
Click this button to pre-populate the list with the [default attribute values](task-defaults-prefs) for the chosen attribute.

**Colour task titles by Priority**\
This option allows you to additionally colour a task's title by its corresponding priority colour. This allows you to hide the priority column and also give a task's priority better visibility.

**Colour task titles by assigned colours**\
Use this option to colour tasks by the colours you have manually assigned.

**No task title colouring (except for due tasks)**\
Specifies that all tasks should use the default Windows text colour, except for tasks which are 'Overdue' or 'Due Today'.

**'Started' task colour**\
Specify a colour to use for all tasks which have already been started.

**'Started Today' task colour**\
Specify a colour to distinguish between tasks that are specifically started 'today' and tasks that have already started.

> **Note**\
> This colour applies to the whole of 'today', even before a task's start time has occured.

**'Due' task colour**\
Specify a colour to use for all due and overdue tasks.

> **Note**\
> this colour will override the task colouring specified above

**'Due Today' task colour**\
Specify a colour to distinguish between tasks that are due 'today' and tasks that are overdue (due yesterday and before).

> **Note**\
> This colour applies to the whole of 'today', even after a task's due time has occured.

**Completed task colour**\
Specify a colour to use for completed tasks.

**Flagged task colour**\
Specify a colour to use for tasks with the flag attribute set.

**Reference Task Colour**\
Specify a colour to use for tasks that are [references to other tasks](reference-tasks).

> **Note**\
> This colour overrides the basic task colouring note above but does not override the 'Due', 'Due Today' or 'Completed' task colours.

-----

### See Also

[Task Comments](task-comments)\
[Reminder Notification Window](show-reminder-dialog)\
[Find Tasks Dialog](find-tasks-dialog)\
[Preferences Dialog](preferences-dialog)\
[Tools Menu](tools-menu)\
[Application Toolbar](ui-toolbar)\
[Edit > Other Task Attributes Menu](edit-other-attrib-menu)
