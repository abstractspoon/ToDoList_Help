# Move Menu

([Menu Bar](ui-menubar) > Move)

![move-menu](/ToDoList_Help/images/screenshots/move-menu.png)

-----

### Description

Provides commands for navigating tasklists and their tasks.

-----

### Menu Commands

**Go To Task...**\
Displays the [Go To Task Dialog](go-to-task-dialog) allowing you to quickly find a task by ID or title and then select it.

**Scroll to Selected Task**\
Immediately scrolls the selected task into view.

-----

**Navigate Back**\
Moves back one place in the task selection history.

> **Note**\
> Manually changing the selection after navigating backwards will clear the selection history forward of that point.

**Navigate Forward**\
Move forward one place in the task selection history. 

-----

**Select Previous Task**\
Selects the previous visible task to the currently selected task. ie collapsed subtasks are ignored.

**Select Next Task**\
Selects the next visible task to the currently selected task.

-----

**Select Task References**\
Locates and highlights all references to the currently selected task.

**Select Reference Task Target**\
Locates the 'real' task to which the currently selected reference task points.

-----

**Select Task Dependencies**\
Locates and highlights all tasks on which the currently selected task is dependent.

**Select Task Dependents**\
Locates and highlights all tasks which have the currently selected task as a dependency.

-----

**Select Previous Top Level Task**\
Moves the selection to the previous top level task in the task list.

> **Note**\
> if the selection is on a sub-task, then the selection will first move to that sub-task's top level parent.

**Select Next Top Level Task**\
Moves the selection to the next top level task in the task list.

-----

**Move Task Up**\
Moves the selected task above the sibling task immediately before it.

**Move Task Down**\
Moves the selected task below the sibling task immediately beneath it.

-----

**Move Task Left (Up One Level)**\
Moves the selected task to the same level as its immediate parent task.

**Move Task Right (Down One Level)**\
Makes the selected task a sub-task of the sibling task immediate before it.

-----

**Move Tasklist Tab Left**\
Moves the active tasklist tab one place to the left, unless it is already in the leftmost position.

**Move Tasklist Tab Right**\
Moves the active tasklist tab one place to the right, unless it is already in the rightmost position.

-----

**Order Tabs by Name**\
Orders the tasklist tabs alphabetically.

> **Note**\
> You can choose to have ToDoList always keep the tabs in alphabetic order via the preferences.

-----

**Move Task View Tab Left**\
Moves the active task view tab (eg. Calendar) one place to the left, unless it is already in the leftmost position.

**Move Task View Tab Right**\
Moves the active task view tab (eg. Calendar) one place to the right, unless it is already in the rightmost position.

-----

### See Also

[Go To Task Dialog](go-to-task-dialog)\
[Tasklist Tab Bar](ui-tasklist-bar)\
[Task Views](views)\
[Main Toolbar](ui-toolbar)
