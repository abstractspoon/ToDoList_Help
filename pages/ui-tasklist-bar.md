# Tasklist Tab Bar

([Menu Bar > View](view-menu) > Bar Visibility)

![tasklist-bar](/ToDoList_Help/images/screenshots/tasklist-bar.png)

-----

### Description

Stretches the full width of the application window, immediately below the [Application Menu Bar](ui-menubar) and [Main Toolbar](ui-toolbar), and provides tabs identifying all loaded (and delay-loaded) tasklists.

* Each tab represents a tasklist.
* The active tasklist is shown in bold text on a lighter background
* Tabs can be closed via their close button or, if this has been hidden in the Preferences, by middle-clicking on the tab.
* The background colour of individual tabs can be changed to make identification easier. [See below](#context-menu).
* Scroll buttons at the right-hand end indicate tabs which can be scrolled into view, using the buttons or the mouse-wheel.

**Note**: The tab bar may be hidden if only [one tasklist is open](user-interface-gen-prefs#tasklist-tab-bar).

-----

### Icons

Each tab may display one of the following icons:  

* ![delayloaded](/ToDoList_Help/images/icons/delayloaded.png) Indicates a delay-loaded tasklist which will only be loaded fully when activated.
* ![readonly](/ToDoList_Help/images/icons/readonly.png) Indicates a read-only tasklist which cannot be edited.
* ![missing](/ToDoList_Help/images/icons/missing.png) Indicates a previously loaded tasklist which could not be found at startup.
* ![checkedin](/ToDoList_Help/images/icons/checkedin.png) Indicates a source-controlled tasklist which is 'checked in' and **cannot** be edited.
* ![checkedout](/ToDoList_Help/images/icons/checkedout.png) Indicates a source-controlled tasklist which is 'checked out' and **can** be edited.
* ![tracked](/ToDoList_Help/images/icons/tracked.png) Indicates that the tasklist is currently [time tracking](time-tracking) a task.

-----

### Tags

Each tab may display a coloured tag in its top-left corner to indicate that the tasklist contains one or more tasks which is 'Due Today' or 'Overdue'. The colour used is the same as that specified in the Preferences.

-----

### Context Menu

The context menu appears after right-clicking on any tab, and combines various tasklist-level commands from multiple menus as described below.

![tasklist-bar-context-menu](/ToDoList_Help/images/screenshots/tasklist-bar-context-menu.png)

| Reload Tasklist               | [File Menu](file-menu)                      |
|  --- | --- |
| Save Tasklist                 | [File Menu](file-menu)                      |
| Save Tasklist As...           | [File Menu](file-menu)                      |
| Archive Completed Tasks       | [Tools Menu](tools-menu)                    |
| Print Tasklist...             | [File Menu](file-menu)                      |
| Tasklist Tab Colour           | [Edit Menu](edit-menu)                      |
| Order Tasklists Tabs by Name  | [View Menu](view-menu)                      |
| Move Tab Left                 | [Move Menu](move-menu)                      |
| Move Tab Right                | [Move Menu](move-menu)                      |
| Close Tasklist                | [File Menu](file-menu)                      |
| Close All Other Tasklists     | [File Menu](file-menu)                      |
| Close All                     | [File Menu](file-menu)                      |
| Source Control                | [Source Control Menu](source-control-menu)  |
| Export Tasks                  | [Tools Menu](tools-menu)                    |
| Email Tasks                   | [File Menu](file-menu)                      |
| Preferences                   | [Tools Menu](tools-menu)                    |
| Show Tasklist in Explorer     | [Tools Menu](tools-menu)                    |
| Copy Tasklist Path            | [Tools Menu](tools-menu)                    |

-----

### See Also

[Application Main Window](ui-main-window)  
[Application Menu Bar](ui-menubar)  
[Main Toolbar](ui-toolbar)  
[Tasklist Tab Bar Preferences](user-interface-gen-prefs#tasklist_tab_bar)
