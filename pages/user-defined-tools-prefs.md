# User Defined Tool (UDT) Preferences

([Menu Bar > Tools Menu > Preferences](tools-menu) > User Defined Tools)

-----

### Description

Allows the configuration of up to 50 tools, each of which can run an external script or application, or automate parts of ToDoList itself.

-----

![udt-prefs](/ToDoList_Help/images/screenshots/udt-prefs.png)

-----

### Toolbar

![udt-prefs-bar-parts](/ToDoList_Help/images/screenshots/udt-prefs-bar-parts.png)  

1.  New External Tool | Creates a new tool for running external scripts or executables, and prompts for an identifiable name |
| 2 | New ToDoList Tool | Creates a new tool for automating ToDoList itself (see screenshot), and prompts for an identifiable name |
|  --- | --- | --- |
| 3 | Edit Tool Label | Begins editing the selected tool's label|
| 4 | Duplicate Tool | Duplicates the selected tool|
| 5 | Delete Tool | Deletes the selected tool|
| 6 | Move Tool Up | Moves the selected tool up one row|
| 7 | Move Tool Down | Moves the selected tool down one row|
| 8 | Display in toolbar | Inserts the tools into the Main Toolbar (or the Custom Toolbar if the Main Toolbar has been hidden|
| 9 | Import UDTs... | Allows you to import existing UDTs that are stored elsewhere in another Preferences file. This can be helpful if you work in a team or have backed up your Preferences and want to restore just the UDTs.|

-----

### Grid

**Tool Name Column**  
Specified the identifying name of the tool used in the [Tools Menu](tools-menu) and toolbar tooltips. This name can be edited via its toolbar item, by single-clicking an already selected tool name, or by pressing `\<F2\>` when the selected item has the focus.

**File Path Column**  
Displays the path to the tool as specified below.

**Arguments Column**  
Displays the command-line arguments for the tool as specified below.

-----

### Tool Details

**Path**\
 Specifies the full path to the application, batch file, or script that you wish to run.

**Arguments**\
 Specifies command-line arguments to be passed to the tool.

To allow you to pass information about the active tasklist and/or the currently selected task, click the ![dropmenu](/ToDoList_Help/images/icons/dropmenu.png) (menu) button to display a menu of data-placeholders which ToDoList will substitute when you run the tool.\
 ![udt_args](/ToDoList_Help/images/screenshots/udt_args.png)

The following table contains all currently supported placeholders (which should always be in **lower-case**):

|Menu Item|Placeholder|Comments|
|  --- | --- | --- |
|ToDoList Pathname|$(todolist)|Full path to the ToDoList executable|
|Tasklist Pathname|$(pathname)|Full path to the active tasklist|
|Tasklist Folder|$(folder)|Full path to the folder containing the active task list|
|Tasklist File Title|$(filetitle)|The filename of the active tasklist without the extension|
|Tasklist Filename|$(filename)|The full filename of the active tasklist|
|Selected Task ID|$(seltid)|ID of the current selected task|
|Selected Task Title|$(selttitle)|Title of the current selected task|
|Selected Task External ID|$(seltextid)|External ID of the current selected task|
|Selected Task Comment|$(seltcomments)|Comments of the current selected task|
|Selected Task File Link|$(seltfile)|File Link of the current selected task|
|Selected Task Alloc By|$(seltallocby)|Name of the person who allocated the current selected task|
|Selected Task Alloc To|$(seltallocto)|Name of the person to whom the current selected task is allocated|
|Selected Task Custom Attribute|$(seltcustom, var_cust1)|Value of the custom attribute with an ID of 'var_cust1' for the current selected task|
|User Date|$(userdate, var_date1, "Date Prompt", default_date)|(see 'User placeholders' below)|
|User Filepath|$(userfile, var_file1, "File Prompt", default_path)|(see 'User placeholders' below)|
|User Folder|$(userfolder, var_folder1, "Folder Prompt", default_folder)|(see 'User placeholders' below)|
|User Text|$(usertext, var_text1, "Text Prompt", default_text)|(see 'User placeholders' below)|
|Today's Date|$(todaysdate)|Date in ISO format|

\> **User placeholders**\
 These placeholders (prefixed by 'user') will cause the user (you) to be prompted to enter information when the UDT is executed. This is useful where the information is not known in advance or it frequently changes.
\>
\> User placeholders typically take 3 additional arguments:
\>
\>  1. A unique variable name (eg. var_text1)
\>  2. An optional prompt string (eg. "Enter your username") which should be quoted
\>  3. An optional default value to display (eg. "anonymous") which should be quoted

**Icon**  
Specifies an identifying image used in the [Tools Menu](tools-menu) and toolbar.

* The ![icon](/ToDoList_Help/images/icons/icon.png) (icon) button selects from ToDoList's built-in icons
* The ![folder](/ToDoList_Help/images/icons/folder.png) (browse) button selects an image file (.ico, .bmp, .png, .jpg) or a executable file from which the the primary icon  will be used.

**Test Tool**  
This allows you to run the selected tool using the currently selected task for data if the arguments require it. On clicking the button, a "Test Tool" window displays to tell you "Tool 'path\name.ext' will be run using the following commandline arguments: '-your args'. It will prompt "Do you want to continue?" with a 'Yes' or 'No' button. The arguments will be filled in with currently available data - you will be prompted if required for user data.

**Run Minimised**  
Runs the tool as a minimised task. Useful for batch files having no user interface.

-----

### See Also

[User Defined Tools](user-defined-tools)  
[Preferences Dialog](preferences-dialog)  
[Tools Menu](tools-menu)  
[Application Toolbar](ui-toolbar)
