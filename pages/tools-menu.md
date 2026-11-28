# Tools Menu

([Menubar](ui-menubar))

![tools-menu](/ToDoList_Help/images/screenshots/tools-menu.png)

-----

### Description

The Tools Menu contains commands for interfacing with 3rd-party apps via Import/Export/Transform, for editing and managing the application Preferences, and for managing the size and complexity of your tasklists via Archiving.

-----

### Menu Commands

**Toggle Dark Mode**  
Prompts to restart the application to display the User Interface in 'Light' or 'Dark' colours.

-----

**Import Tasks...**  
Opens the [Import Tasks Dialog](import-tasks-dialog) to import a variety of other file formats into a tasklist. These formats include: outline, Freemind, GanttProject, My Life Orgnaised and Microsoft Outlook.

**Export Tasks...**  
Opens the [Export Tasks Dialog](export-tasks-dialog) to convert the active tasklist into one of a variety of formats. These formats include HTML, simple text, csv, Freemind, GanttProject, My Life Organised, and iCalendar.

-----

**Transform Tasklist**  
Opens the [Transform Tasks Dialog](transform-tasklist-dialog) to convert the active tasklist into an HTML document using a XSL stylesheet.

-----

**Analyse Logged Time**  
Opens the [Analyse Logged Time Dialog](analyse-logged-time-dialog) to post-process [Time Tracking](time-tracking) log files into more digestible reports.

**View Task Log File**  
Opens the log file for the active tasklist in the application registered in Windows to handle CSV files.

**Note**: If the registered application is Microsoft Excel, it is essential to close Excel before attempting to track the time on any other tasks because Excel places a lock on its files.

-----

**Archive Completed Tasks**  
Copies completed tasks to an archive file, and optionally removes them from the source task list depending on your preferences.

**Archive Selected Tasks**  
This allows you to archive tasks irrespective of their completed status. This is useful for when tasks are abandoned or cancelled and it would be inappropriate to mark them as complete to allow them to be archived.

-----

**Show Tasks Due**  
Open a window summarising all the tasks due on the current day, the following day, or on one of a number of longer time frames.  
![tools-due-tasks-submenu](/ToDoList_Help/images/screenshots/tools-due-tasks-submenu.png)

-----

**Show Tasklist in Explorer**  
Opens Windows Explorer to the folder containing the active tasklist.

**Copy Tasklist Path**  
Copies the full path of the active tasklist to the Windows Clipboard. This path is **not** quoted.

-----

**Preferences...**  
Displays the [Preferences Dialog](preferences-dialog) for configuring ToDoList.

-----

**Cleanup Ini Preferences...**  
Displays the [Cleanup Ini Preferences Dialog](cleanup-ini-dialog) for deleting old or unwanted tasklist settings from the .ini file.

-----
**Import Preferences into Registry**  
If for whatever reason you decide that you no longer wish to use an ini file for your preferences, this option allows you to import your existing ini file and all its settings into the registry and then switch to using the registry.

**Export Preferences from Registry**  
If you have been using the registry to store your settings but then decide that you would prefer to use an ini file, perhaps because it's more portable and would allow you to run ToDoList off a USB drive, then this option will export your registry settings to an ini file (in the same folder as ToDoList.exe) and then switch to using it.

-----

**User Defined Tools**  
Lists the external tools you have set up in the [UDT Preferences](user-defined-tools-prefs).

-----

**Enable Debug Logging**  
Enables or disables discrete logging to a CSV file for the purposes of debugging a problem. Usually you'll only enabled if requested by the software developer.

**View Debug Log File**  
Opens the CSV log file in whichever application has been registered in Windows to handle CSV files.

**Note**: If the registered application is Microsoft Excel, it is essential to close Excel before attempting to track the time on any other tasks because Excel places a lock on its files.

-----

**Anonymise Tasklist**  
When The software developers determine that a reported problem might only be investigated with a facsimile of your data, you may be asked for an anonymised copy of your tasklist.

**Anonymise Task Log File**  
Likewise when the reported problem appears to be caused by issues within your Time Spent log files.

**Note**: The process of anonymisation is not reversible and the developer will not be able to see your data.
**Note**: You are under no obligation to provide your private data, encrypted or not, but it may hamper resolution if you do not!

-----

### See Also

[User-Defined Tools](user-defined-tools)  
[Cleanup Ini Preferences Dialog](cleanup-ini-dialog)  
[Preferences Dialog](preferences-dialog)  
[Archiving Tasks](archives)  
[Tracking Task Time](time-tracking)  
[Analyse Logged Time Dialog](analyse-logged-time-dialog)  
[Export Tasks Dialog](export-tasks-dialog)  
[Import Tasks Dialog](import-tasks-dialog)  
[Menu Bar](ui-menubar)  
[Toolbar](ui-toolbar)  
[User-Defined-Tools](User-Defined-Tools)
