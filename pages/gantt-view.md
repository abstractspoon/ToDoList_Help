# Gantt Chart View

![under-construction-common](page>includes/under-construction-common)

([Menu Bar > View](view-menu) > Activate View > Gantt Chart)

![gantt-view](/ToDoList_Help/images/screenshots/gantt-view.png)

-----

### Description

For project management, a Gantt chart shows how tasks are related to one another in time. Definitions can be found here. The Gantt view allows the relationships to be viewed and modified. For example, a task can be visually linked to follow another task which must be completed before it.

Supports:
* [Direct editing of task titles](#tree_operations)
* [Direct editing of task icons](#tree_operations)
* [Direct editing of the task hierarchy](#tree_operations)
* [Direct editing of task start and due dates](#date_operations)
* Completion checkboxes.
* Indirect editing of other attributes via the [Task Context Menu](task-context-menu)

Does not support:
* Multiple-selection (coming in 9.3).


---

| Day         | Restricts dragging to day boundaries |  
| Half-day    | Restricts dragging to day and half-day boundaries |  
| Week        | Restricts dragging to week boundaries |  
| No snapping | Applies no snapping when dragging |  


-----

### Toolbar

![gantt-view-bar-parts](/ToDoList_Help/images/screenshots/gantt-view-bar-parts.png)  

1. Specifies the horizontal scale of the right-hand pane.
2. Specifies the snapping mode when dragging in the right-hand pane.  
| Day         | Restricts dragging to day boundaries |  
| Half-day    | Restricts dragging to day and half-day boundaries |  
| Week        | Restricts dragging to week boundaries |  
| No snapping | Applies no snapping when dragging |  

1. Scrolls 'Today' into view.
2. Opens the [Create Task Dependency Dialog](gantt-view-new-depends-dialog) for creating a new dependency between two tasks.
3. Opens the [Edit Task Dependency Dialog](gantt-view-edit-depends-dialog).
4. Opens the [Delete Task Dependency Dialog](gantt-view-delete-depends-dialog).
5. Opens the [Preferences Dialog](gantt-view-prefs-dialog) for configuring the view.
6. Opens this page.
7. Restricts the data range by dragging the end markers. If the range has been reduced, the highlighted portion can be dragged to move the entire range. Double-clicking the highlighted part will reset the range.

**Note**: Some large datasets may need their date range reduced (item 9.) before all scale options (item 1.) are available. This is due a limitation in Windows.

-----

### Tree Operations

![basic-tree-ops-common](page>includes/basic-tree-ops-common)

-----

### Date Operations

**Dragging the ends of a task**\
 Dragging the ends will adjust the task's start or due date, effectively changing its duration.


**Note**: A task with a dependency cannot have its start date dragged because this is defined by the end date of its dependency.


**Dragging the centre of a task**\
 Dragging a task anywhere other than its ends will move the entire task without changing its duration.


**Note**: A task with a dependency cannot be dragged because its position is defined by the end date of its dependency.


**Right-clicking on a task**\
 Right-clicking a task will display the application-provided [Task Context Menu](task-context-menu) with more editing opportunities.

-----

### See Also

[Gantt Chart Preferences Dialog](gantt-view-prefs-dialog)  
[Gantt Chart > Delete Task Dependency Dialog](gantt-view-delete-depends-dialog)  
[Gantt Chart > Edit Task Dependency Dialog](gantt-view-edit-depends-dialog)  
[Gantt Chart > Create Task Dependency Dialog](gantt-view-new-depends-dialog)  

[Task Views](views)  
[View Menu](view-menu)
