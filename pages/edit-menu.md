# Edit Menu

([Menu Bar](ui-menubar) > Edit)

![edit-menu](/ToDoList_Help/images/screenshots/edit-menu.png)

-----

### Description

Provides access to all task editing commands.

**Note**: All task-editing actions can be applied to multiply-selected tasks unless noted otherwise.

-----

### Menu Commands

**Undo**  
Undoes the last task-editing action.

**Note**: If the focus is on an edit control then the last text change is undone.

**Redo**  
Reapplies the last undone task-editing action.

-----

**Tasklist Tab Colour**  
![tasklist-tab-colour-submenu](/ToDoList_Help/images/screenshots/tasklist-tab-colour-submenu.png)

* **Set...**\ 
 Sets the color of the active tasklist's tab.

* **Clear**\ 
 Clears any existing colour applied to active tasklist's tab.

-----

**Edit Task Title**  
Initiates in-place editing of the task title.

**Note**: This can also be accomplished by:

* Pressing <F2>
* Single-clicking on the task title text of an already selected task.
* Double-clicking on a none-parent task

**Note**: This operation is disabled if more than one task is selected.

-----

**Other Task Attributes**

See [Other Task Attributes Menu](edit-other-attrib-menu)

-----

**Lock Task Attributes**  

Locks the selected task against any further editing except the 'Lock' itself.

-----

**Set Reminder**  
Opens the [Set Task Reminder Dialog](set-task-reminder-dialog).

**Clear Reminder**  
Clears any existing reminder for the selected task.

-----

**Insert Date**  
Inserts only the current date (formatted according to your regional settings in Control Panel) into the focused edit control (typically the comments field).

**Insert Time**  
Inserts only the current time (formatted according to your regional settings in Control Panel).

**Insert Date and Time**  
Inserts both the current date and time (formatted according to your regional settings in Control Panel).

**Note**: These operations are disabled when the focus is neither on a edit control, nor on the Comments field.

-----

**Spell Check** >  
![edit-spellcheck-submenu](/ToDoList_Help/images/screenshots/edit-spellcheck-submenu.png)

* **Task Title**\ 
 Runs the [Spell Checker](spell-check-dialog) on the selected task's title text.

* **Task Comments**\ 
 <WRAP>Runs the [Spell Checker](spell-check-dialog) on the selected task's comment text.\ 
 \ 
 **Note**: This is currently only supported by [Simple Text Comments](simple-text-comments) and [Rich Text Comments](rich-text-comments)</WRAP>

* **Active Tasklist**\ 
 Runs the [Spell Checker](spell-check-dialog) on all the task titles of the active tasklist.

-----

**Cut**  
Copies the selected task to the Windows clipboard and then deletes it from the tasklist.

**Copy**  
Copies the selected task to the Windows clipboard.

**Note**: the titles of the selected tasks are also copied to the Windows clipboard, separated by new lines.

**Copy As**  
![edit-copyas-submenu](/ToDoList_Help/images/screenshots/edit-copyas-submenu.png)

* **Text**\ 
 Copies the selected task to the Windows Clipboard in a formatted text format.

* **HTML**\ 
 Copies the selected task to the Windows Clipboard(s) in HTML.

* **Task Link**\ 
 Copies the selected task to the Windows clipboard in the format `tdl://<task ID>`, for pasting into another task's File Link field or Comments field **within the same tasklist** to link back to the original task. \ 
 \ 
 **Note**: Following task links in the comments field requires the CTRL key to be pressed when you click.

* **Task Link (full)**\ 
 Copies the selected task to the Windows clipboard in the format `tdl://<tasklist>?<task ID>`, for creating links to tasks **in a different tasklist**.

* **Task Dependency**\ 
 Copies the selected task ID to the Windows clipboard for pasting into the [Attribute Editor](ui-attrib-editor) > Dependency field, to create a dependency **within the same tasklist**. \ 
 \ 
 **Note**: This method has largely been superceded by the [Task Dependencies Dialog](task-dependency-dialog).

* **Task Dependency (full)**\ 
 Copies the selected task to the Windows clipboard in the format `tdl://<tasklist>?<task ID>` for creating dependencies on a tasks **in another tasklist**. \ 
 \ 
 **Note**: This method has largely been superceded by the [Task Dependencies Dialog](task-dependency-dialog).

* **Task Path**\ 
 This copies the full path of the selected task to the Windows clipboard.

-----

**Paste as Subtask of Selected Task**  
Pastes the tasks or text currently on the Windows Clipboard as subtasks of the currently selected task. Pasting text will open the [Import Tasks from Windows Clipboard Dialog](paste-import-dialog).

**Paste Below Selected Task**  
Pastes the tasks or text currently on the Windows Clipboard as siblings beneath the currently selected task. Pasting text will open the [Import Tasks from Windows Clipboard Dialog](paste-import-dialog).

**Note**: When copying and pasting tasks, the time estimates and actual time spent are also pasted, which may be undesirable. To change values for the pasted tasks, select the pasted tasks and then change their values in the appropriate edit field - all selected tasks will be equally affected.

**Note**: Copy/Paste does not affect time logged to the tasklist's related .csv file. That seems obvious of course, but given the above where time spent is duplicated on paste, it's important to recognize that after a paste the time logged in the CSV file will not be in balance with the .tdl file.

**Paste as Reference**  
Pastes the last copied tasks as subtasks of the currently selected task in the form of [Task References](reference-tasks).

-----

**Paste Task Attributes**  
Pastes the attributes of the last individually copied task onto the currently selected task via the [Paste Task Attributes Dialog](paste-task-attrib-dialog).

-----

**Delete Selected Task**  
Deletes the currently selected task(s).

**Note**: You will be prompted to confirm the deletion unless you have disabled this feature in the preferences.  
**Note**: If the selected task has subtasks, these will also be deleted.

**Delete All Tasks**  
Deletes **all** the tasks in the active task list, not just filtered/visible tasks.

**Note**: You will be prompted to confirm the deletion unless you have disabled this feature in the preferences.

-----

**Select All**  
Selects all filtered/visible tasks in the active tasklist. Does not include subtasks within collapsed parent tasks.

-----

**Find Tasks...**  
Displays [Find Tasks Dialog](find-tasks-dialog) for configuring rule-based task searches. Such searches can also be applied as task filters.

-----

**Find/Replace in Task Titles...**  
Displays the [Replace in Task Titles Dialog](tasks-find-replace-dialogs) for searching and replacing text substrings across all task titles.

**Find/Replace in Comments...**  
Displays the [Replace in Task Comments Dialog](tasks-find-replace-dialogs) for searching and replacing text substrings across all task comments.

-----

**Quick Find**  
Sets the focus to the [Quick Find](ui-toolbar) field in the toolbar, after which ToDoList will match whatever you type to task titles and/or task comments.

**Find Next**  
This will find the next occurrence of the currently typed text.

**Find Prev**  
This will find the previous occurrence of the currently typed text.

-----

### See Also

[Edit > Other Task Attributes Menu](edit-other-attrib-menu)  
[Paste Task Attributes Dialog](paste-task-attrib-dialog)  
[Set Task Reminder Dialog](set-task-reminder-dialog)  
[Spell Checking Dialog](spell-check-dialog)  
[Task Comments](task-comments)  
[Task Dependencies Dialog](task-dependency-dialog)  
[Import Tasks from Windows Clipboard Dialog](paste-import-dialog)  
[Reference Tasks](reference-tasks)  
[Menu Bar](ui-menubar)
