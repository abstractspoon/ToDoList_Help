# MySQL Database Storage

([Menu Bar > File](file-menu) > Open From > MySQL Database)\
([Menu Bar > File](file-menu) > Save To > MySQL Database)

-----

### Description

Allows tasklists to be stored on a server which supports [MySQL Database](https://en.wikipedia.org/wiki/MySQL) connections.

-----

### Connect to Database Dialog (Login)

![mysql-login-dialog](/ToDoList_Help/images/screenshots/mysql-login-dialog.png)

**Server**\
Specifies the address of the database server.

**Port**\
Specifies the port through which to access the database.

**Database**\
Specifies the database containing the required tasklist.

**Username**\
Specifies a valid username to log into the database.

**Password**\
Specifies the required password corresponding to the username.

**Connect**\
Closes the dialog and attempts a server connection. If the connection is successful the [dialog displays setup](#setup).

**Cancel**\
Close the dialog without taking any action.

-----

### Connect to Database Dialog (Setup)<a id="setup"/>

Specifies the minimum required table and columns for storing tasklists.

![mysql-setup-dialog](/ToDoList_Help/images/screenshots/mysql-setup-dialog.png)

**Table**\
Specifies the table containing the tasklists.

**ID**\
Specifies a unique and persistent value for identifying a tasklist. Can be any type supporting uniqueness.

**Name**\
Specifies a name to identify a tasklist in ToDoList's user-interface. Must be `<varchar>`.

**XML**\
Specifies the location for storing the tasklist's XML. Must be `<longtext>'.

**OK**\
Closes the dialog and attempts to access the specified table. If the access is successful a [dialog for selecting a tasklist](#browse) is displayed.

**Cancel**\
Close the dialog without taking any action.

-----

### Open Tasklist & Save Tasklist Dialogs<a id="browse"/>

![mysql-browse-dialogs](/ToDoList_Help/images/screenshots/mysql-browse-dialogs.png)

**Database**\
Displays the address of the server which has been logged into. (Read-only)

**Modify...**\
Allows logging into a different database if required.

**Grid**\
Displays available tasklists.

**Tasklist**
  * **Open Tasklist**\
  Specifies the name of the selected tasklist. (Read-only).

  * **Save Tasklist**\
  Specifies the name with which to save the tasklist.

**Filter**\
Allows optional filtering of the tasklist names.

**OK**\
Closes the dialog and performs the Open/Save operation.

**Cancel**\
Close the dialog without taking any action.

-----

### See Also

[File Menu](file-menu)\
[FTP Server Storage](ftp-server-storage)
