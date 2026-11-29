# General User Interface Preferences

([Menu Bar > Tools > Preferences](preferences-dialog) > User Interface > General)

-----

### Description

Provides options for configuring various high-level user-interface elements.

-----

### General

![ui-gen-prefs](/ToDoList_Help/images/screenshots/ui-gen-prefs.png)

**Position edit fields**  
Places the [Attribute Editor](ui-attrib-editor) either **Below** the active task-view, or to its **Right** or **Left**.

**Position comments**  
Places the [Task Comments](task-comments) either **Below** the active task-view, or to its **Right** or **Left**.

**'Stack' edit fields and comments when they occupy the same position (left, right, or below)**  
This option only has effect when [Comments](task-comments) and [Attribute Fields](task-attributes) are both placed on the same side of the [Task View](views). As an example of how this affects the display:

* When both are at the bottom, and this field is unchecked, the attribute Editor will appear above the Task Comments.
* When both are at the bottom, and this field is checked, Task Comments will display on the bottom left and the Attribute Editor on the bottom right.

**'Stack' comments above (or left of) edit fields**  
Reverses the default order of stacking noted above.

**Only show menu commands for visible columns/edit fields**  
Use this to trim unwanted menu commands off the menu.

**Move the input focus to the tasklist when the [Enter] is pressed**  
Wherever the focus is, this option will move the focus back to the tasklist when the `<Enter>` key is pressed.

**Note**: This behaviour is not enabled on the [Comments](task-comments) field because the usual intent then is to create a new line.

**Use the following theme**  
ToDoList comes with some simple themes. Use one of the predefined themes or write one of your own using one of the predefined themes as a template.

**Show default task icons in icon selection dialog**  
ToDoList comes with a 100 built-in icons with which to tag your tasks. Enable this option if you want to supply your own icons instead.

**Show close buttons on tabs**  
This places an `X` button on individual tasklist and task view tabs to simplify their closing.

**Note**: You can also close tabs by middle-clicking on a tab.
**Note**: If you disable this option then a single `X` button for closing the active tasklist is placed at the far right-end of the menu bar instead.

-----

### Filtering

![ui-gen-filter-prefs](/ToDoList_Help/images/screenshots/ui-gen-filter-prefs.png)

**Show default Filters in 'Filter Bar'**  
ToDoList comes with a number of default filters, made available by the [Filter Bar](filter-bar#show) and [Filter Tasks Dialog](filter-tasks-dialog#show). If you would rather only use your own custom filters made using the [Find Task Dialog](find-tasks-dialog) then you can use this option to hide the default filters.

**Allow multi selection in the filter droplists**  
This turns on the checkbox selection mode in the filter droplists allowing you to select more than one item to filter on.

**Restore tasklist filters when restarting ToDoList**  
This allows you to control whether ToDoList saves and restores the current filters on a tasklist when you close and then re-open it.

**Automatically re-filter after editing**  
This can be handy if for instance you are filtering on incomplete tasks and then you complete one of those incomplete tasks. With this option turned on that newly completed tasks is instantly filtered out.

**When filtering by 'Title, match on**  
  * **Titles only**\ 
 Search only the text of a task's title, even if the first comment line displays with the title in the [Task View](views).\ 
  
  * **Titles and comments**\ 
 Search both the text of a task's title and the whole of its comments.\ 
  
  * **Any text field (eg. Allocated To, External ID, etc)**\ 
 Search all of a task's text-type attributes including its title and comments, but (currently) excluding custom attributes.

-----

### Sorting

![ui-gen-sort-prefs](/ToDoList_Help/images/screenshots/ui-gen-sort-prefs.png)

**Always sort completed tasks below other tasks**  
This is handy if you want to collate all the completed tasks at the bottom of the parent task whilst sorting the rest by whatever field you have selected.

**Note**: This option does not apply to 'Unsorted'.

**Automatically resort after editing**
Resorts the task view immediately after editing a task attribute which affects the sort.

**Allow sorting by clicking on column headers**
Supports clicking on column headers to resort the active task view by that column.

-----

### Main Toolbar

![ui-gen-toolbar-prefs](/ToDoList_Help/images/screenshots/ui-gen-toolbar-prefs.png)

**'New Task' button places task...**  
Because there are more than one 'New Task' menu commands this option allows you to control which one the toolbar button refers to.

**'New Subtask' button places subtask...**  
Because there are more than one 'New Subtask' menu commands this option allows you to control which one the toolbar button refers to.

-----

### Task Comments

![ui-gen-comments-prefs](/ToDoList_Help/images/screenshots/ui-gen-comments-prefs.png)

**Show comments even when the task view is maximised**  
The option ensures that the Comments field remains visible when you select ['Menu Bar > View > Maximise Tasklists](view-menu)'.

**Update all tasklists when the comments field is resized**  
This option ensures that the comments field remains the same height or width regardless of which tasklist you change it on.

**Include web link when pasting browser content**  
Appends a hyperlink back to the web page from which content is pasted.

-----

### Tasklist Tab Bar

![ui-gen-tabbar-prefs](/ToDoList_Help/images/screenshots/ui-gen-tabbar-prefs.png)

**Hide tab bar when only one tasklist is open**  
If you prefer a more consistent user interface then deselecting this option will ensure that the tab bar is always visible even when you only have a single task list open.

**Stack tab bar items**  
Choosing this option if you want to be able to see every tab at all times. Without this option Windows provided scrollbuttons to enable you to scroll tabs into view.

**Keep tabs ordered by name**  
As you load tasklists this option will keep their tabs ordered alphabetically.

-----

### Default Task View Visibility

By default all [Task Views](views) are visible for any tasklist loaded. However if you find that you don't use certain views then you can choose to have these not appear by default for previously unopened tasklists.

![ui-gen-taskview-prefs](/ToDoList_Help/images/screenshots/ui-gen-taskview-prefs.png)

![task-views-common](page>includes/task-views-common)

-----

### See Also

[Application Toolbar](ui-toolbar)  
[Filter Bar](filter-bar)  
[Filter Tasks Dialog](filter-tasks-dialog)  
[Main Application Window](ui-main-window)  
[Preferences Dialog](preferences-dialog)  
[Task Comments](task-comments)  
[Task Views](views)  

[New Task Menu](new-task-menu)  
[Sort By Menu](sort-menu)  
[Tools Menu](tools-menu)  
[View Menu](view-menu)
