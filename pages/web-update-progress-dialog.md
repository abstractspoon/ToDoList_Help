# Web Update Progress Dialog

([Menu Bar > Help](help-menu) > Check for Updates)

![web-update-progress-dialog](/ToDoList_Help/images/screenshots/web-update-progress-dialog.png)

----

### Description

Displays progress in the currently installed version to the latest.

> **Note**\
> Each step displays `<Done!>` after completion.

-----

### Progress

**1. Downloading latest update...**\
Downloads the zip file of the latest available version to a temporary location.

**2. Unzipping update...**\
Unzips the downloaded zip file to a temporary location.

**3. Backing-up installation folder...**\
Backs up the currently installed version to a temporary location.

**4. Copying updated files to installation folder...**\
Overwrites the currently installed version with the downloaded version.

**5. Removing backup files...**\
Deletes all temporary files and restarts ToDoList.

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)\
Opens this page.

**Cancel**
1. Cancels the install
2. Restores the original installed version
3. Displays a confirmation message
4. Restarts ToDoList.

> **Note**\
> This button is disabled after the completion of step 3.

-----

### See Also

[Web Update Prompt Dialog](web-update-prompt-dialog)\
[Help Menu](help-menu)
