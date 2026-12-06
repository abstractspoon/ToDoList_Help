# Gantt Chart Preferences Dialog

([Menu Bar > View > Activate View > Gantt Chart](gantt-chart-view) > Preferences)

![gantt-view-prefs-dialog](/ToDoList_Help/images/screenshots/gantt-view-prefs-dialog.png)

-----

### Description

Provides options for configuring the [Gantt Chart View](gantt-view).

-----

### General

**Decades start on year '1' instead of year '0'.**\
Not eveyone agrees on the answer to the question ["What year Does A Decade Start On?”](https://en.wikipedia.org/wiki/Decade).
 
**Display 'Allocated To' after task's gantt bar**\
Shows the name of the person allocated to a task after the gantt 'bar' in the right-hand pane.

**Display 'Task Title' after task's gantt bar**\
Shows the title of a task after the gantt 'bar' in the right-hand pane.

**Show '% Complete' as progress on task's gantt bar**\
Displays the completion for the task as a progress bar inside the gantt 'bar'.

**Auto-scroll to task when selecting**\
Horizontally scrolls the view to ensure that the 'bar' of the selected task is visible after selection.

**Treat tasks with the following tag as 'Milestones':**\
Tasks having the specified value as a 'Tag' will be displayed with a diamond shape at the location of the 'Due' date.

**Column Visibility**\
Select those columns to appear in the left hand pane (tree part).

-----

### Colours

**'Bar' colour for tasks having no colour**\
Specifies the colour with which to draw tasks having no active colour. Otherwise such tasks will be drawn using the default Windows background and border colours, typically 'white' and 'grey'.

**Parent Tasks**

* **Use default colours**\
Shows parent tasks with their assigned colours or the colours assigned by the application.

* **Use no colour**\
Shows parent task 'bars' with a black border and white fill.

* **Use this colour**\
Specify the colour for displaying parent tasks 'bars'.

-----

### Dates

**Auto-calculate parent dates to include all subtasks**

* **Display collapsed parent tasks as 'rollups'**\
Renders hidden subtasks within the parent 'bar' as if they were visible. This can have an effect on performance for large hierarchies.

**Calculate missing 'Start' dates as being the earlier of the task's 'Due' date and 'today'**\
No further explanation required.

**Calculate missing 'Due' dates as being the later of the task's 'Start' date and 'today'**\
No further explanation required.

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)\
Opens this page.

**OK**\
Closes the dialog and updates the [Gantt Chart View](gantt-view).

**Cancel**\
Closes the dialog without taking any action.

-----

### See Also

[Gantt Chart View](gantt-view)\
[Gantt Chart > Delete Task Dependency Dialog](gantt-view-delete-depends-dialog)\
[Gantt Chart > Edit Task Dependency Dialog](gantt-view-edit-depends-dialog)\
[Gantt Chart > Create Task Dependency Dialog](gantt-view-new-depends-dialog)\
[Task Views](views)\
[View Menu](view-menu)
