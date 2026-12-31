# Import Tasks Dialog

([Menu Bar > Tools](tools-menu) > Import Tasks...)

![import-dialog](/ToDoList_Help/images/screenshots/import-dialog.png)

-----

### Description

Imports tasks from a 3rd-party format, and creates a new tasklist or inserts the tasks into the active tasklist.

-----

### Format Field

Choose from a range of import formats.\
![import-formats](/ToDoList_Help/images/screenshots/import-formats.png)

{% include_relative includes/import-format-common.md %}

-----

### Import From Fields

**File**\
The path of the file whose contents will imported. Disabled for Microsoft Outlook.

**Windows Clipboard**\
Text (of the required format) to be imported. Disabled for Microsoft Outlook.

* **Refresh**\
Reloads the text from the Windows Clipboard. 

> **Note**\
> This will overwrite any manual changes made to the text.

-----

### Import To Fields

**New tasklist**\
Creates a new empty tasklist to receive the imported tasks

**Active tasklist**\
Imports the tasks into the active tasklist at one of the following locations:

* After selected task
* Bottom of tasklist
* Subtask of selected task
* Top of tasklist

> **Note**\
> The imported tasks receive new task IDs regardless of their similarity to existing tasks.

**Merge into active tasklist**\
Merges the imported tasks into the active tasklist.

* **Match by task title**\
Looks for an existing task having the exact same name as the imported task

* **Match by task ID**\
Looks for an existing task having the same ID as the imported task

> **Note**\
> Any tasks that don't match are added with new IDs.

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)\
Opens this page.

**OK**\
Closes the dialog and imports the specified tasks. This may result in further dialogs opening for the chosen format.

**Cancel**\
Closes the dialog without taking any action.

-----

### See Also

[Export Tasks Dialog](export-tasks-dialog)\
[Importing/Exporting Preferences](import-export-prefs)\
[Tools Menu](tools-menu)
