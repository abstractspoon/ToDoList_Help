# Kanban View

([Menu Bar > View](view-menu) > Activate View > Kanban)

![kanban-view](/ToDoList_Help/images/screenshots/kanban-view.png)

### Description

Presents a horizontally scrolling multi-column interface, in which tasks are partitioned into different visual groups. Tasks can be dragged between columns to represent sequential processes. Task titles and icons can also be edited in the view.

Supports:
* [Direct editing of task titles](#operations).
* [Direct editing of task icons](#operations).
* [Direct editing of task attributes](#operations).
* Completion checkboxes.
* Multiple-selection within one column.
* Indirect editing of other attributes via the [Task Context Menu](task-context-menu).

Does not support:
* Changing the task hierarchy.

-----

### Toolbar

![kanban-view-bar-parts](/ToDoList_Help/images/screenshots/kanban-view-bar-parts.png)\

1. Which task attribute should be used for constructing the columns. This list will also include any supported Custom Attributes.
2. An optional task attribute for grouping within the same column. Similar to grouping in the [List View](list-view).
3. Options for configuring the Kanban View 
    * **Hide `<none>` group**\
     Hides tasks whose 'Group By' value is empty (eg. Undefined 'Status').
    * **Hide empty columns**\
     Dynamically hides columns which contain no tasks.
    * **Hide parent tasks**\
      Hides all parent tasks, leaving only leaf tasks.
    * **Hide subtasks**\
      Hides all subtasks, leaving only top-level tasks.
    * **Sort \<none\> group below other groups**\
      Sorts the `<none>` group below all other groups.
    * **Sort groups ascending**\
     Sorts groups from 'low' values at the top, to high values at the bottom.
4. Opens the [Kanban Preferences Dialog](kanban-view-prefs-dialog).
5. Opens this page.

-----

### Operations

**Dragging a task between columns**\
This is the primary activity in this view.
* Dragging a task between columns will modify the value of the specific attribute being 'tracked' to match the target column.

* Dragging a task (back) to the 'backlog' column will clear the 'tracked' attribute value.

* When the 'tracked' attribute is multi-value (eg. Category or Tags), holding down the [Ctrl] key when dragging allows a task to be 'copied' to multiple columns, each of whose attribute value gets added to the task.

**Clicking a task's icon**\
Clicking the task icon will display the [Select Task Icon Dialog](select-task-icon-dialog) just as if you had accessed it so via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Clicking the ![flag](/ToDoList_Help/images/icons/flag.png) (flag)**\
Toggles the task's 'Flag' attribute.

**Clicking the ![pin](/ToDoList_Help/images/icons/pin.png) (pin)**\
Fixes the task to the top of the column.

**Double-clicking a task**\
Double-clicking a task will begin a task title edit, just as if you had accessed it via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Right-clicking a task**\
Right-clicking a task will display the application-provided [Task Context Menu](task-context-menu) with more opportunities for editing the task.

-----

### See Also

[Kanban Preferences Dialog](kanban-view-prefs-dialog)

[View Menu](view-menu)\
[Task Views](views)
