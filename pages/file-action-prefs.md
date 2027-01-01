# File Action Preferences

([Menu Bar > Tools > Preferences](preferences-dialog) > File Actions)\
([Menu Bar > Tools > Preferences](preferences-dialog) > File Actions (More))

-----

### Description

Configures actions to be taken after certain file operations.

-----

### After Loading a Tasklist

![file-actions-loading-prefs](/ToDoList_Help/images/screenshots/file-actions-loading-prefs.png)

**Notify me if the tasklist is read-only**\
This will pop up a message box so that you are fully aware that the file is not editable. 

> **Note**\
> The readonly status is also shown in the title bar.

**Notify me of all tasks due (and overdue)**\
This will display a formatted list of all tasks and sub-tasks that are due on or before a variety of date options. It's useful for project management to ensure tasks get attention if they are due:

* On that day
* On the following day
* By the end of that week
* By the end of the following week
* By the end of that month
* By the end of the following month

You have the same options to see due tasks [when switching tasklists](#when-switching-tasklists).

**Archive completed tasks**\
This will archive completed tasks to a separate task list based on the settings immediately below.

> **Note**\
> You can also manually archive tasks from menu > Tools.

**Refresh my active 'Find Tasks' search**\
If you keep the Find Tasks dialog open all the time then ToDoList can update the search results whenever you open a new tasklist.

**Expand all tasks**\
Expands all parent tasks eevry time the tasklist is opened. Otherwise, only the previously expanded parent task will be restored.

-----

### Archiving

Archiving is handy for maintaining a lean task list which only contains incomplete tasks. Archive tasks using the menu\>Tools archive options. However, there may also be times when you will not want your archived items to be removed from the tasklist. See page dedicated to [Archives](archives).

![file-actions-archiving-prefs](/ToDoList_Help/images/screenshots/file-actions-archiving-prefs.png)

**Remove archived tasks from the tasklist**\
This will remove the completed tasks from the tasklist after they have been archived. Note that this is not automatic.

**Unless they are flagged**\
This will not remove tasks if they have the flag attribute set.

**Only when all the task's subtasks and siblings are also complete**\
Prevents archiving until all the task's siblings and subtasks have been completed. This is useful when you are calculating a task's completion state based on the completion state of its children.

**Display a warning if I attempt to add or delete tasks from an archive**\
Because the archive represents a record of exactly what tasks were completed you may want to ensure that it is not modified. Unfortunately you can't set the read-only flag, else the archiving won't work either. This option will ensure that any accidental edits produce a warning before the change is made.

-----

### When Switching Tasklists

![file-actions-switching-prefs](/ToDoList_Help/images/screenshots/file-actions-switching-prefs.png)

**Notify me of all tasks due (and overdue)**\
Displays a list of all due and overdue tasks in the activated tasklist. The options are exactly the same as seen above, under [After Loading a Tasklist](#after-loading-a-tasklist).

-----

### Due Task Notifications

These are simple popup notifications which list all the currently due and overdue tasks.

![file-actions-due-prefs](/ToDoList_Help/images/screenshots/file-actions-due-prefs.png)

**Display notifications in HTML**\
Displays the notification in a browser window as an alternative to a text view. This allows more extensive text formatting options.

* **Show comments a simple text**\
Check to avoid styling on the comments which might not translate well in HTML.

* **Using the following stylesheet**\
By default the HTML is produced by ToDoList's internal HTML engine, but you can optionally specify a stylesheet to be used to transform the XML. This is the equivalent of a Transform operation filtered by Due tasks.

**Show task titles only**\
Excludes all task attributes except the task title for a much leaner view.

**Only display tasks allocated to `<person>`**\
Lists only those tasks assigned to the specified individual.

-----

### Backup

Backup is a crucial part of any software's operation. ToDoList's backup occurs whenever a tasklist is saved. More specifically, the .tdl file already on disk is copied **before** the recently edited .tdl file is saved. The name of backups takes the following format:

`<tasklist name>.<version>.<date_time>.<extension>`

eg. `Testing.6_9_6_0.2015-08-18_22-35-35.tdl`

![file-actions-backup-prefs](/ToDoList_Help/images/screenshots/file-actions-backup-prefs.png)

**Keep backup copies of tasklists before saving**\
Preserves snapshots of all tasklists whenever they are saved. Used for forensic purposes and to recover from data loss due to crashes or other interruptions.

> **Note**\
> It is recommented that you always enable backups!

**Backup to Folder**\
An alternative location for storing backups and how that location is to be handled:
* **Folder is relative to tasklist**
* **Folder is relative to the application**
* **Folder is full path**

**Keep 'x' most recent backups**\
This allows you to control how many backups you want to keep  of each tasklist. When this limit is reached ToDoList deletes the oldest backup to make space.

> **Note**\
> Task time logs are also backed up at the same time.

-----

### Saving

Tasklists can be saved on a schedule and/or when events occur according the following options:

![file-actions-saving-prefs](/ToDoList_Help/images/screenshots/file-actions-saving-prefs.png)

**Auto-save tasklists every 'x' minutes**\
When checked, a save occurs at the specified interval.

**Auto-save when switching tasklists**\
Clicking the tab to move to a different .tdl file triggers a save of the one being left.

**Auto-save tasklists when application loses focus**\
Helpful when making changes and then minimizing, or when moving to another application. Eliminates the need to manually Save just in case you move to a different app and the system malfunctions.

**Auto-save tasklists before running external tools**\
A save is performed before a [User-Defined Tool](user-defined-tools) is executed, because external tools typically operate on the tasklist file.

**Automatically export after saving**\
Combines saving a tasklist with silently exporting it to the specified format.

* **HTML format**\
An HTML rendering of the tasklist is saved to the tasklist folder as \<tasklist name\>.html. (See **Export to folder** below.)\

  * **Use the following stylesheet**\
This allows an XSLT translation to be applied to the data to customize the report format.

* **Other format**\
This lists the same formats as the [Export Tasks Dialog](export-tasks-dialog).
{% include_relative includes/export-format-common.md %}

> **Note**\
> It is assumed that the specified exporter has already been appropriately configured.

* **Export filtered tasks only**\
Exports only those tasks matching the current filter.

* **Export to folder**\
Saves the exported file to a location other than the same folder as the tasklist, which is the default.

-----

### See Also

[Preferences Dialog](preferences-dialog)\
[Application Toolbar](ui-toolbar)\
[Transform Tasklist Dialog](transform-tasklist-dialog)\
[Tools Menu](tools-menu)\
[Tools Menu > Transform Tasklist](tools-menu)\
[Tools Menu](tools-menu) > Archive Deleted/Selected Tasks\
[Tools Menu](tools-menu) > Show Tasks Due
