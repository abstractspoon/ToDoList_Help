# Print (and Print Preview) Tasks Dialogs

([Menu Bar > File](file-menu) > Print/Print Preview).

![print-preview-dialog](/ToDoList_Help/images/screenshots/print-preview-dialog.png)

-----

### Description

Provides options for printing the active tasklist (with or without preview).

<WRAP info>
ToDoList uses uses an embedded instance of Internet Explorer for all its printing functionality.  

This is achieved by first converting the active tasklist to HTML, and then passing it to Internet Explorer.  
</WRAP>

-----

### Report Fields

![report-details-common](page>includes/report-details-common)

-----

### Layout Fields

![print-preview-dialog-layout-tab](/ToDoList_Help/images/screenshots/print-preview-dialog-layout-tab.png)

**Stylesheet**  
Transforms the active tasklist using an XSLS stylesheet.  

See '[Transform Tasklist Dialog](transform-tasklist-dialog)' for more information.

**Simple web page**  
Converts the active tasklist to one of three simplified HTML layouts:
* Paragraph  
* Table  
* Wrapped  

See [Web Page Exporter](impexp-web-page) for more information.

**Image of active task view**  
Saves the active view to a PNG file, before wrapping it in HTML.  

See '[File Menu](file-menu) > Save Tasklist View to Image…' for more information.

**Other HTML exporter**  
Specifies one of the following other HTML exporters to use:
* [Report Builder (.html)](impexp-report)

-----

### Task/Attribute Selection Fields

![print-preview-dialog-sel-tab](/ToDoList_Help/images/screenshots/print-preview-dialog-sel-tab.png)

![export-tasks-common](page>includes/export-tasks-common)

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)  
Opens this page.

**OK**  
Closes the dialog and forwards the selected tasks and attributes to Internet Explorer for printing.

**Cancel**  
Closes the dialog without taking any action.

-----

### See Also

[File Menu](file-menu)  
[Importing/Exporting Preferences](import-export-prefs)  
[Export Tasks Dialog](export-tasks-dialog)  
[Transform Tasklist Dialog](transform-tasklist-dialog)  
[File Menu](file-menu) > Save Tasklist View to Image  
[Report Builder (.html)](impexp-report)  
[Web Page Exporter](impexp-web-page)
