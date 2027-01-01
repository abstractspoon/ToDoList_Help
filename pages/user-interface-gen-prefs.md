# General User Interface Preferences

([Menu Bar > Tools > Preferences](preferences-dialog) > User Interface > General)

-----

### Description

Provides options for configuring various high-level user-interface elements.

-----

### General

![ui-gen-prefs](/ToDoList_Help/images/screenshots/ui-gen-prefs.png)

**Position edit fields**\
Places the [Attribute Editor](ui-attrib-editor) relative to the active task-view:
* Below
* Right
* Left

**Position comments**\
Places the [Task Comments](task-comments) relative to the active task-view:
* Below
* Right
* Left

**'Stack' edit fields and comments when they occupy the same position (left, right, or below)**\
This option only has effect when [Comments](task-comments) and [Attribute Fields](task-attributes) are both placed on the same side of the [Task View](views). As an example of how this affects the display:

* When both are at the bottom, and this field is <ins>unchecked</ins>, the attribute Editor will appear above the Task Comments.

* When both are at the bottom, and this field is <ins>checked</ins>, Task Comments will display on the bottom left and the Attribute Editor on the bottom right.

**'Stack' comments above (or left of) edit fields**\
Reverses the default order of stacking noted above.

**Only show menu commands for visible columns/edit fields**\
Use this to trim unwanted menu commands off the menu.

**Move the input focus to the tasklist when the [Enter] is pressed**\
Moves the focus back to the tasklist when the `<Enter>` key is pressed, except when the focus is in the [Comments](task-comments) field because the usual intent then is to create a new line.

**Use the following colour theme**\
A list of themes for colouring the main user-interface.

**Show default task icons in icon selection dialog**\
ToDoList comes with a 100 built-in icons with which to tag your tasks. Enable this option if you want to supply your own icons instead.

**Show close buttons on tabs**\
This places an `X` button on individual tasklist and task view tabs to simplify their closing.

> **Note**\
> You can also close tabs by middle-clicking on a tab.

> **Note**\
> If you disable this option then a single `X` button for closing the active tasklist is placed at the far right-end of the menu bar instead.

-----

### Filtering

![ui-gen-filter-prefs](/ToDoList_Help/images/screenshots/ui-gen-filter-prefs.png)

**Show default Filters in 'Filter Bar'**\
ToDoList comes with a number of default filters, made available by the [Filter Bar](filter-bar#show) and [Filter Tasks Dialog](filter-tasks-dialog#show). If you would rather only use your own custom filters made using the [Find Task Dialog](find-tasks-dialog) then you can use this option to hide the default filters.

**Allow multi selection in the filter droplists**\
This turns on the checkbox selection mode in the filter droplists allowing you to select more than one item to filter on.

**Restore tasklist filters when restarting ToDoList**\
This allows you to control whether ToDoList saves and restores the current filters on a tasklist when you close and then re-open it.

**Automatically re-filter after editing**\
This can be handy if for instance you are filtering on incomplete tasks and then you complete one of those incomplete tasks. With this option turned on that newly completed tasks is instantly filtered out.

**When filtering by 'Title, match on**\
 * **Titles only**\
Search only the text of a task's title, even if the first comment line displays with the title in the [Task View](views).\

  * **Titles and comments**\
Search both the text of a task's title and the whole of its comments.\

  * **Any text field (eg. Allocated To, External ID, etc)**\
Search all of a task's text-type attributes including its title and comments, but (currently) excluding custom attributes.

-----

### Sorting

![ui-gen-sort-prefs](/ToDoList_Help/images/screenshots/ui-gen-sort-prefs.png)

**Always sort completed tasks below other tasks**\
This is handy if you want to collate all the completed tasks at the bottom of the parent task whilst sorting the rest by whatever field you have selected.

> **Note**\
> This option does not apply to 'Unsorted'.

**Automatically resort after editing**\
Resorts the task view immediately after editing a task attribute which affects the sort.

**Allow sorting by clicking on column headers**\
Supports clicking on column headers to resort the active task view by that column.

-----

### Main Toolbar

![ui-gen-toolbar-prefs](/ToDoList_Help/images/screenshots/ui-gen-toolbar-prefs.png)

**'New Task' button places task...**\
Specifies which of the 'New Task' menu commands will be executed when the toolbar button is clicked.

**'New Subtask' button places subtask...**\
Specifies which of the 'New Subtask' menu commands will be executed when the toolbar button is clicked.

-----

### Task Comments

![ui-gen-comments-prefs](/ToDoList_Help/images/screenshots/ui-gen-comments-prefs.png)

**Show comments even when the task view is maximised**\
Ensures that the Comments field remains visible when you select ['Menu Bar > View > Maximise Tasklists](view-menu)'.

**Update all tasklists when the comments field is resized**\
Ensures that the comments field remains the same height or width regardless of which tasklist you switch to.

**Include web link when pasting browser content**\
Appends a hyperlink back to the origin web page from which the content was copied.

-----

### Tasklist Tab Bar

![ui-gen-tabbar-prefs](/ToDoList_Help/images/screenshots/ui-gen-tabbar-prefs.png)

**Hide tab bar when only one tasklist is open**\
Removes the [Tasklist Tab Bar](ui-tasklist-tabbar) when only a single tasklist is loaded.

**Stack tab bar items**\
Displays loaded tasklist tabs in multiple rows when the alternative would be to present a single row with scroll-buttons at the right-hand end for scrolling tabs into view.

**Keep tabs ordered by name**\
Ensures that tasklist tabs remain alphabetically sorted from left to right.

> **Note**\
> Combining this option with stacked tabs can produce counter-intuitive results because Windows can reorder the rows when a tab is selected.

-----

### Default Task View Visibility

By default all [Task Views](views) are visible for any tasklist loaded. However if you find that you don't use certain views then you can choose to have these not appear by default for previously unopened tasklists.

![ui-gen-taskview-prefs](/ToDoList_Help/images/screenshots/ui-gen-taskview-prefs.png)

{% include_relative includes/task-views-common.md %}

-----

### See Also

[Application Toolbar](ui-toolbar)\
[Filter Bar](filter-bar)\
[Filter Tasks Dialog](filter-tasks-dialog)\
[Main Application Window](ui-main-window)\
[Preferences Dialog](preferences-dialog)\
[Task Comments](task-comments)\
[Task Views](views)\

[New Task Menu](new-task-menu)\
[Sort By Menu](sort-menu)\
[Tools Menu](tools-menu)\
[View Menu](view-menu)
