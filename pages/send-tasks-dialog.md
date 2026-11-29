# Email Tasks Dialog

([Menu Bar > File](file-menu) > Email Tasks)

![email-dialog](/ToDoList_Help/images/screenshots/email-dialog.png)

-----

### Description

In addition to Import and Export of tasks with other applications, ToDoList can invoke your local software to e-mail task information. While named "Send Tasks", this feature is invoked from menu>File>Email Tasks, or by right-clicking one or more tasks, and selecting "Email Selected Task(s)". After selecting tasks and attributes, click OK. The requested data is passed to your default email client.

There are considerations for moving a tasklist from one system to another. The tasklist is like any other, and can/should only be opened with the same version of ToDoList. Note also that the recipient will open the tasklist with their profile which may have different preferences than the sender. So calculated fields may be interpreted differently. And file references to your local system will be included in the tasklist, but the files for these references will not go with the tasklist.

-----

### Related Fields

**Send**  
Specifies how to send your tasks.
* **As a tasklist**\ 
 Exports the active tasklist to the specified format and attaches the file to the email.

* **As text in the email body**\ 
 Exports the active tasklist to the specified format and inserts the contents of the file into the body of the email.

**Format**
![export-format-common](page>includes/export-format-common)

![export-tasks-common](page>includes/export-tasks-common)

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)  
Opens this page.

**OK**  
Closes the dialog and passes the selected tasks to Windows for emailing.

**Cancel**  
Closes the dialog without taking any action.

-----

### See Also

[File Menu](file-menu)  
[Export Tasks Dialog](export-tasks-dialog)  
[Importing/Exporting Preferences](import-export-prefs)
