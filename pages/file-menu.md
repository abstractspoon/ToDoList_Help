# File Menu

([Menu Bar](ui-menubar) > File)

![file-menu](/ToDoList_Help/images/screenshots/file-menu.png)

-----

### Description

This menu provides commands for creating, opening, saving and closing tasklists. Additionally there are commands to encrypt (password-protect) your tasklists and to print them.

-----

### Menu Commands

**New Tasklist**\
Adds a new tasklist to the set of tabs. The first action should be to set a project description and then Save the file with a new name. If time is applied to a tasklist without a name, the data is saved as "untitled.log".

-----

**Open Tasklist**\
Opens an existing tasklist, which may exist on a removeable drive (floppy, zip), on your hard disk or on a network.

**Reload Tasklist**\
Allows you to reload the active tasklist should it have been changed outside of ToDoList either by you or by someone else.

> **Note**\
> If you have made changes to the tasklist you will be asked to confirm that you wish the changes to be overwritten.

-----

**Open Archive**\
Each tasklist may have a corresponding archive file where completed tasks are moved to periodically (see Tools > Archive Completed Tasks). Occasionally you may need to restore an archived task or need to look in the archive file to report on what tasks were completed. This option allows easy access.

> **Note**\
> you could also open the archive via **File > Open Tasklist**.

-----

**Save Tasklist**\
Manually saves any modifications to the active tasklist. This can be done automatically every 'x' minutes. See the related [File Action Preferences](file-action-prefs#savingfile-action-preferences)

**Save Tasklist As...**\
Allows you to save an existing tasklist to another file name and/or location. The new tasklist becomes the current tasklist. The existing file is closed and can be re-opened.

**Save All**\
Saves all the open tasklists which have modifications.

-----

**Save Tasklist View to Image...**\
Saves the active view to a PNG file.

> **Note**\
> If the view has scrollbars, then these are 'unrolled' both vertically and horizontally so that the saved image appears as if the view had been resized to eliminate the scrollbars.

-----

**Open From**\
**Save To**

Provides access to external storage for your tasklists.

![file-storage-menu](/ToDoList_Help/images/screenshots/file-storage-menu.png)

* [FTP Server](storage-ftp-server)
* [MySQL Database](storage-mysql-db)

-----

**Encrypt Tasklist**\
Enables/Disables encryption of the active tasklist.

> **Note**\
> This is the way to password-protect a tasklist. The tasklist is encrypted so that no one can see the data without the password, even if the file is opened with other tools.

You are prompted to enter and verify a password. A password prompt displays whenever an encrypted tasklist is opened. Without entering a correct password, the tasklist will remain in the tab bar but cannot be accessed. Select the tab to get the password prompt.

> **Note**\
> Encryption occurs when you next save the tasklist, not at the point you provide your password.

When a tasklist is encrypted, a checkmark will be displayed next to the **Encrypt Tasklist** file item. Selecting this option again will allow you to turn off encryption after you have and entered the correct password.

**Change Password...**\
Change the password for the encrypted tasklist. Disabled for a non-encrypted tasklist.

-----

**Print...**\
Opens the [Print Tasks Dialog](print-tasks-dialog).

**Print Preview**\
Opens the [Print Preview Tasks Dialog](print-tasks-dialog).

-----

**Reset Version Number**\
Each time a tasklist is saved, an internal Version Number is incremented. This resets the tasklist version number to 1.

-----

**Close Tasklist**\
Closes the active tasklist, prompting you to save any changes as necessary. The tasklist is removed from the tab bar when closed.

**Close All Other Tasklists**\
All tasklists are closed except the currently selected file. A prompt displays for unsaved files.

**Close All**\
Closes all open tasklists, prompting you to save any changes as necessary.

-----

**Recent Tasklists**\
Displays a sub-menu containing up to 16 most recently opened tasklists for easy access.

> **Note**\
> you can disable this feature in [Preferences](general-prefs). (See "Keep track of most recently used (MRU) tasklists")

-----

**Email Tasks**\
Opens the [Email Tasks Dialog](send-tasks-dialog) for sending selected tasks or an entire tasklist to an email recipient.

> **Note**\
> the tasklist must have been previously saved before it can be sent as an attachment.

-----

**Exit**\
Closes ToDoList, prompting you to save any changes as necessary.

-----

### See Also

[Email Tasks Dialog](send-tasks-dialog)\
[File Action Preferences](file-action-prefs)\
[FTP Server Storage](storage-ftp-server)\
[MySQL Database Storage](storage-mysql-db)\
[Print / Print Preview Tasks Dialogs](print-tasks-dialog)
