# Week Planner View

{% include_relative includes/under-construction-common.md %}

![week-planner-view](/ToDoList_Help/images/screenshots/week-planner-view.png)

-----

### Description

Provides a horizontally and vertically scrolling view of up to 28 days (columns), as an alternative to the [Calendar View](calendar-view).

Supports:
* [Direct editing of task titles](#operations).
* [Direct editing of task icons](#operations).
* [Direct editing of task start and due dates](#operations).
* [Direct editing of task custom attribute dates](#operations).
* [Time blocking](#time-blocking).
* Indirect editing of other attributes via the [Task Context Menu](task-context-menu).

Does not support:
* Multiple-selection.
* Completion checkboxes.
* Editing the task hierarchy.

-----

### Toolbar

![week-planner-view-bar-parts](/ToDoList_Help/images/screenshots/week-planner-view-bar-parts.png)

1. Specifies the active month. Remains synchronised as the view is scrolled.
2. Specifies the active year. Remains synchronised as the view is scrolled.
3. Scrolls the 'Today' column into view.
4. Changes the view to show a single day.
5. Changes the view to show three days.
6. Changes the view to show a single week.
7. Changes the view to show two weeks.
8. Changes the view to show four weeks.
9. Opens the [New Time Block Dialog](week-planner-view-new-block-dialog).
10. Deletes the currently selected time block.
11. Duplicates the currently selected time block.
12. Opens [Edit Time Block Series Dialog](week-planner-view-mod-block-dialog) for the currently selected time block.
13. Deletes the time block series containing the currently selected time block.
14. Opens the [Week Planner Preferences Dialog](week-planner-view-prefs-dialog).
15. Opens this page.
16. Displays the active month, year and week number.
17. Displays a clickable link to scroll the currently selected task into view.

-----

### Operations

**Dragging the ends of a task**\
Dragging the ends will adjust the task's start or due date, effectively changing its duration.

> **Note**\
> A task with a dependency cannot have its start date dragged because this is defined by the end date of its dependency.

**Dragging the middle of a task**\
Dragging a task anywhere other than its ends will move the entire task without changing its duration.

> **Note**\
> A task with a dependency cannot be dragged because its position is defined by the end date of its dependency.

> **Note**\
> A task can also be dragged between the upper and lower panes to switch from a multi-day tasks to a intra-day task, or vice versa.

**Single-clicking a task's icon**\
Clicking the icon will display the [Select Task Icon Dialog](select-task-icon-dialog) just as if you had accessed it so via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Double-clicking a task**\
Double-clicking a task will begin a task title edit, just as if you had accessed it via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Right-clicking a task**\
Right-clicking a task will display one of two context menus:\
1. **[Task Context Menu](task-context-menu)**\
The application-provided context menu which appears when you right-click on a task.\

2. **Custom Date Attribute Context Menu**\
![calendar-view-custom-date-context-menu](/ToDoList_Help/images/screenshots/week-planner-view-custom-date-context-menu.png)\
 A context menu which appears when you right-click on a [Custom Date Attribute](custom-attributes#date) for a task.

-----

### Time Blocking

Time blocking creates visual work plans for overlapping projects.

Consider this simple example where time blocks have been created for three overlapping tasks to ensure that adequate time has been assigned to each and so there's no confusion about the current task to work on.

![week-planner-view-time-blocking](/ToDoList_Help/images/screenshots/week-planner-view-time-blocking.png)

-----

### See Also

[Week Planner Preferences Dialog](week-planner-view-prefs-dialog)\
[Week Planner > New Time Block Dialog](week-planner-view-new-block-dialog)\
[Week Planner > Edit Time Block Series Dialog](week-planner-view-mod-block-dialog)\

[View Menu](view-menu)\
[Task Views](views)
