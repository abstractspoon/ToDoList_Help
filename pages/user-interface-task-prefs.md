# Tasklist Attribute Preferences

([Menu Bar > Tools > Preferences](preferences-dialog) > User Interface > Tasklist Attributes)

-----

### Description

Provides options to configure the visibility of task-level features within the [Task Tree](tree-view) and [List View](list-View) (and other views to a lesser degree).

-----

### Date/Time Formatting

![ui-task-attrib-date-prefs](/ToDoList_Help/images/screenshots/ui-task-attrib-date-prefs.png)

**Hide 'Start' and 'Due' dates for completed tasks**\
This is just one of a number of options for reducing clutter and visiually separating complete and incomplete tasks.

**Hide zero 'Times Periods' and 'Costs'**\
Again this helps reduce visual clutter by not rendering the time or cost when it is zero.

**Display dates in ISO format**\
The ISO date format is non-locale specific format which ensures that no matter where you are, dates will always look identical.

> **Note**\
> ToDoList always stores dates in ISO format when saving them to disk or when exporting.

**Include the weekday when displaying dates**\
Prefixes the date with the abbreviated name of its corresponding day of week (eg. 'Wed').

**Round 'Time Periods' to whole numbers**\
Displays 'Time Estimate' and 'Time Spent' values as simple integer values.

**Display 'Time Periods' times in HMS format**\
Displays times in (what's referred to in TDL as) HMS format. This is not specifically Hours, Minutes, and Seconds. For example, 1.5 hours becomes 1h30m, and 2.75 days becomes 2d6h. If a task is estimated at 50 hours, where 1 day = 8 hours and one week = 5 days, then the value displayed is 1w1d. Large hour values display like 2y5m - that's 2 years and 5 months with days truncated.

> **Note**\
> the length of a week and the length of a day are those specified elsewhere in the Preferences.

**Append the user's 'Created By' name when pasting the 'Date/Time'**\
Include the user's name (as specified in the [Preferences](task-defaults-prefs)) after the pasted date and/or time.

**Append the following text when pasting the 'Date/Time'**\
Includes the specified text after the pasting date and/or time.

-----

### Task Completion

![ui-task-attrib-done-prefs](/ToDoList_Help/images/screenshots/ui-task-attrib-done-prefs.png)

**Show a 'partially-complete' checkbox for incomplete parent tasks with completed subtasks**\
Shows a ![mixed](/ToDoList_Help/images/icons/mixed.png) (mixed-state) checkbox instead of the usual checked/unchecked icons when incomplete parent tasks have one or more completed subtasks.

**Show checkbox beside task's title when completion column is hidden**\
Displays the completion checkbox to the left of the task title text when it is not explicitly in its own column.

> **Note**\
> Disabling this option allows completion checkboxes to be entirely hidden from the user interface. Useful in cases where ToDoList is being used for content unrelated to tasks.

**Strike-through completed tasks**\
Displays a horizontal line through the text of completed tasks to distinguish them more clearly.

> **Note**\
> This can make task titles more difficult to read with certain fonts and sizes.

**Hide '% Complete' for completed tasks**\
Reduces visual clutter by <ins>not</ins> displaying '100%' for completed tasks.

**Show '% Complete' as a progress bar**\
Displays task progress as a horizontal bar within the '% Completion' column.

> **Note**
> The '% completion' column can be widened to provide a more granular progress bar.

**Hide zero '% Complete' (0%)**\
Reduces visual clutter by <ins>not</ins> displaying '0%' for tasks having no progress.

**Set '% Complete' increment to `<value>`**\
Controls how much to 'step' the percent completion by when incrementing or decrementing.

-----

### Other Fields

![ui-task-attrib-other-prefs](/ToDoList_Help/images/screenshots/ui-task-attrib-other-prefs.png)

**Hide 'Priority' number**\
Prevent a task's Priority value being rendered over the coloured box.

**Limit the number of 'Priority/Risk' levels to `<value>`**\
Restricts the allowable range for a task's Priority and Risk values. Does not affect values already assigned to tasks.

**Show 'Reminders' as dates and times**\
Displays the actual date and time of a reminder, instead of the ![reminder](/ToDoList_Help/images/icons/reminder.png) (bell) icon.

**Hide the splitter bar between task titles and attribute columns**\
Reduces the width of the splitter bar to 1 pixel.

**Show task infotips**\
Displays a multi-line tooltip summarising all task attribute values when the mouse cursor is hovered over a task in the tasklist.

* **Limit length of comments shown to `<value>` characters**\
Reduces the display of lengthy comments to prevent large and unwieldy info-tips.

**Display comments after a task's title**\
Renders task comments after the task title text in the Task Tree and List View.

* **Display only the first line of comments**\
Reduces the rendered comments to just the first line.

> **Note**\
> the task view horizontal scrollbar does not extend to accommodate this extra text.

**Show Parent tasks with a folder icon**\
Identifies parent tasks using the default Windows Explorer icon for folders.

> **Note**\
> Manually specifying an icon for a parent will override this parent folder icon.

**Show columns on the right of the task tree**\
Displays task titles on the left hand side of the view and the attribute columns on the right. Also applies to the [List View](list-view).

**Show non-file links as text**\
By default ToDoList displays file links using the icon of their registered applications. This option displays filelinks having no registered icon as raw text.

**Set focus to tasklist whenever ToDoList is activated**\
Moves focus the the current task view when the ToDoList is brought to the foreground via the Windows Taskbar or `<Alt>+<Tab>`.

**Display the selected task's path in header bar**\
In task lists with many tasks, each of which has many subtasks, it is very easy to lose track of just where you are. This option will display the path of the currently selected task in the Task Tree and List View's header.

**Limit width of columns to `<value>` pixels**\
Prevents excessively wide text attributes columns.

**Always hide parent task's in List View**\
Hides parent tasks in the List View and removes the corresponding item from the Options droplist.

**Display 'File Link' images as thumbnails**\
Displays a thumbnail of the actual image file in place of the registered app's icon.

-----

### See Also

[Task Tree View](tree-view)\
[List View](list-view)\
[Default Task Attribute Preferences](task-defaults-prefs)\
[Preferences Dialog](preferences-dialog)\
[Tools Menu](tools-menu)\
[Application Toolbar](ui-toolbar)
