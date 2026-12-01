# List View

[(Menu Bar > View](view-menu) > Activate Task View > List View)

![list-view](/ToDoList_Help/images/screenshots/list-view.png)

-----

### Description

Presents the tasklist as a single 'flat' list without the hierarchical indentation of the [Task Tree](tree-view). The most useful aspect of this is that it allows for sorting all tasks top-to-bottom in one range, allowing you to (for instance):

* Find a task having a specific ID wherever it might exist in the tasklist (sort by Task ID)
* Find all tasks whose names begin with 'Fix' (sort by Title)
* Find all tasks falling within a certain date range (sort by Start or Due Dates)

**Note**: Having found and selected your tasks of interest, you can switch back to the [Task Tree](tree-view) and have those same tasks remain selected even though they may be far apart within the hierarchy.

-----

### Toolbar

![list-view-bar-parts](/ToDoList_Help/images/screenshots/list-view-bar-parts.png)  

1. Groups tasks by the unique values of the specified attribute.
2. Options for configuring the List View:
    * **Hide `<none>` group**\
      Hides the tasks whose 'Group By' value is empty (eg. Undefined Status)
    * **Hide collapsed tasks**\
      Hides the subtasks whose parent is collapsed in the [Task Tree](tree-view)
    * **Hide parent tasks**\
      Hides all parent tasks
    * **Sort \<none\> group below other groups**\
      Sorts the `<empty>` group at the very bottom of all other groups
    * **Sort groups ascending**\
      Sorts groups from 'low' values at the top, to high values at the bottom.

-----

### Creating Tasks

{% include_relative includes/creating-tasks-common.md %}

-----

### Moving tasks

To move one or more pre-selected tasks to a different location (or parent) you have the following options:

* 'Cut and Paste' the selected tasks using the keyboard and/or mouse (`<Ctrl+X>`, `<Ctrl+V>`)

**Note**: Changing the task hierarchy is disabled in the List View via other means because the unstructured nature of the list makes the end results are very difficult to predict and impossible to represent.

-----

### Deleting Tasks

{% include_relative includes/deleting-tasks-common.md %}

-----

### Selecting Tasks

{% include_relative includes/task-selection-common.md %}

-----

### See Also

[View Menu](view-menu)  
[Task Views](views)  
[Task Tree](tree-view)
