# FTP Server Storage

([Menu Bar > File](file-menu) > Open From > FTP Server)\
([Menu Bar > File](file-menu) > Save To > FTP Server)

-----

### Description

Allows tasklists to be stored on a server which supports [File Transfer Protocol](https://en.wikipedia.org/wiki/File_Transfer_Protocol) (FTP) connections.

-----

### Connect to Server Dialog

![ftp-login-dialog](/ToDoList_Help/images/screenshots/ftp-login-dialog.png)

**Server**\
Specifies the address of the server supporting FTP.

**Username**\
Specifies a valid username to log into the server.

**Password**\
Specifies the required password corresponding to the username.

**Anonymous Login**\
Specifies that the server supports logging in <ins>without</ins> a username and password.

**Proxy & Port**\
Specifies an optional proxy address and port number for accessing the server.

**OK**\
Closes the dialog and attempts a server connection. If the connection is successful a [dialog for selecting a tasklist](#browse) is displayed.

**Cancel**\
Close the dialog without taking any action.

-----

### Select File to Download & Save As Dialogs<a id="browse"/>

![ftp-download-dialog](/ToDoList_Help/images/screenshots/ftp-browse-dialogs.png)

**Server**\
Displays the address of the server which has been logged into. (Read-only)

**Modify...**\
Allows logging into a different server if required.

**Current Folder** <a id="folder"/>\
Displays the path to the currently navigated folder, relative to the root directory of the server. (Read-only)

**Toolbar**

![ftp-toolbar-parts](/ToDoList_Help/images/screenshots/ftp-toolbar-parts.png)

1. Navigates to the parent of [Current Folder](#folder).
2. Specifies how to display items in the 'Grid': **Large Icons**, **Small Icons**, **List**, or **Details**.

**Grid**\
Displays files and sub-folders within [Current Folder](#folder).

**Remote file name**
  * **Select File to Download**\
  Specifies the name of the tasklist to download. This file must exist.

  * **Save As**\
  Specifies the name with which the tasklist is to be saved.

**Files of type**\
Specifies which file types to display in the grid.

**OK**\
Closes the dialog and performs the Open/Save operation.

**Cancel**\
Close the dialog without taking any action.

-----

### See Also

[File Menu](file-menu)\
[MySQL Database Storage](mysql-db-storage)
