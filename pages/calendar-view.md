# Calendar Task View

([Menu Bar > View](view-menu) > Activate View > Calendar)

![calendar-view](/ToDoList_Help/images/screenshots/calendar-view.png)

### Description

Presents tasks in a vertically scrolling grid where each row represents a whole week, and allowing up to 9 weeks (rows) simultaneously.

Supports:
* [Direct editing of task titles](#main_calendar_operations).
* [Direct editing of task icons](#main_calendar_operations).
* [Direct editing of task start and due dates](#main_calendar_operations).
* [Direct editing of task custom attribute dates](#main_calendar_operations).
* Indirect editing of other attributes via the [Task Context Menu](task-context-menu).

Does not support:
* Multiple-selection.
* Completion checkboxes.
* Changing the task hierarchy.

Optionally displays a [Mini Calendar Bar](calendar-view-mini) to the left of the Main View, both for navigational purposes and for showing date-related statistics as a heat-map.

<WRAP info>
This plugin is based on the excellent work of Frederic Rezeau, Matt Gullett, and Ali Rafiee, first published on [CodeProject](https://en.wikipedia.org/wiki/CodeProject).
</WRAP>

-----

### Toolbar

![calendar-view-bar-parts](/ToDoList_Help/images/screenshots/calendar-view-bar-parts.png)  

1. Shows the number of weeks to be simultaneously visible.
2. Shows the current snap mode in operation
3. Scrolls the 'Today' cell into view
4. Opens the [Calendar Preferences Dialog](calendar-view-prefs-dialog).
5. Opens this page.
6. Displays a hyperlink to scroll the selected task into view.

-----

### Main Calendar Operations

**Dragging the ends of a task**\ 
 Dragging the ends will adjust the task's start or due date, effectively changing its duration.\ 
 <WRAP indent>**Note**: A task with a dependency cannot have its start date dragged because this is defined by the end date of its dependency.</WRAP>

**Dragging the middle of a task**\ 
 Dragging a task anywhere other than its ends will move the entire task without changing its duration.\ 
 <WRAP indent>**Note**: A task with a dependency cannot be dragged because its position is defined by the end date of its dependency.\ 
 **Note**: A task can also be dragged vertically to another week (row).</WRAP>

**Single-clicking a cell's ![drop](/ToDoList_Help/images/icons/drop.png) (overflow) button**\ 
 Clicking the overflow button will display a scroolbar allowing hidden tasks to be temporarily scrolled into view.

**Single-clicking a task's icon**\ 
 Clicking the icon will display the [Select Task Icon Dialog](select-task-icon-dialog) just as if you had accessed it so via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Double-clicking a task**\ 
 Double-clicking a task will begin a task title edit, just as if you had accessed it via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Right-clicking a task**\ 
 Right-clicking a task will display one of two context menus:  
1. **[Task Context Menu](task-context-menu)**\ 
 The application-provided context menu which appears when you right-click on a task.\ 
  
2. **Custom Date Attribute Context Menu**\ 
 ![calendar-view-custom-date-context-menu](/ToDoList_Help/images/screenshots/calendar-view-custom-date-context-menu.png)\ 
 A context menu which appears when you right-click on a [Custom Date Attribute](custom-attributes#date) for a task.

-----

### Mini Calendar Bar Operations

See [Mini Calendar Bar](calendar-view-mini) for more information.

-----

### See Also

[Calendar Preferences Dialog](calendar-view-prefs-dialog)\ 
 [Mini-Calendar Bar](calendar-view-mini)  
[View Menu](view-menu)  
[Task Views](views)
