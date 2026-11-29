# Evidence Board View

![under-construction-common](page>includes/under-construction-common)

([Menu Bar > View](view-menu) > Activate View > Evidence Board)

![evidence-board-view](/ToDoList_Help/images/screenshots/evidence-board-view.png)

-----

### Description

Presents tasks as 'pieces of evidence' on a 'pin board', connected by user-defined 'lengths of string'.

Supports:
* [Direct editing of task titles](#operations).
* [Direct editing of task icons](#operations).
* Indirect editing of other attributes via the [Task Context Menu](task-context-menu).
* Multiple-selection

Does not support:
* Changing the task hierarchy.
* Completion checkboxes.

<WRAP info>
The additional information needed to maintain connections and task locations is stored as private metadata on each task, and is not accessible either to the application or to other views.
</WRAP>

-----

### Toolbar

![evidence-board-view-bar-parts](/ToDoList_Help/images/screenshots/evidence-board-view-bar-parts.png)  

1. Provides options for configuring the Evidence Board View. <WRAP>
| Draw connections on top          | Displays the start and end of connections over the top of the task title and/or image. Otherwise connections are terminated at the edge of the task. |
|  --- | --- |
| Draw pins                        | Draws a filled circle at both ends of the connection. |
| Show 'Visible Date Range' slider | Displays a slider at the right end of the toolbar for controlling the displayed data range. See 13. below |
</WRAP>
1. Specifies which connection types to display.<WRAP>
| Dependency          | Displays dependencies between tasks. The colour is specified in the [Evidence Board Preferences Dialog](evidence-board-view-prefs-dialog) |
|  --- | --- |
| Parent Child        | Displays hierarchical relationships between tasks. The colour is specified in the [Evidence Board Preferences Dialog](evidence-board-view-prefs-dialog) |
| Untyped             | Displays having no user-defined type |
| <zero or more user-defined types> | Displays specific user-defined types |
</WRAP>
1. Zooms the view out to the full extents (as shown in the screenshot above).
2. Zooms the view in to show text at normal resolution.
3. Opens the [Evidence Board New Connection Dialog](evidence-board-view-new-conn-dialog).
4. Opens the [Evidence Board Modify Connection Dialog](evidence-board-view-mod-conn-dialog).
5. Expands all tasks to show their first 'File Link' which is also an image.
6. Collapses all tasks to hide their image.
7. Allows a background image to be assigned to the view.
8. Clears any background image assigned to the view.
9. Opens the [Evidence Board Preferences Dialog](evidence-board-view-prefs-dialog).
10. Opens this page.
11. Restricts the data range by dragging the end markers. If the range has been reduced, the highlighted portion can be dragged to move the entire range. Double-clicking the highlighted part will reset the range.

-----

### Operations

**Dragging a task**\ 
 Dragging a task by its title or image will reposition the task, after which the 'board' will resize to accommodate the new position. This allows the 'board' to be enlarged by dragging tasks outside its border.

<WRAP indent>
**Note**: Multiple tasks can be dragged by first selecting then with a selection box or by holding down the `<Ctrl>` key and clicking the tasks.
</WRAP>

**Dragging from the centre of a task**\ 
 Dragging the 'box' which appears when you mouse-over a task will begin the creation of a new connection. After dropping the connection on a different task, the [Evidence Board New Connection Dialog](evidence-board-view-new-conn-dialog) will open to customise the connection's attributes.

<WRAP indent>**Note**: If a background image has been specified (as shown above) then the end of a new connection can be dropped directly on to the image, where it will remained anchored.
</WRAP>

**Clicking a task's icon**\ 
 Clicking the icon will display the [Select Task Icon Dialog](select-task-icon-dialog) just as if you had accessed it so via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Double-clicking on a task**\ 
 Double-clicking a task's title will begin a task title edit, just as if you had accessed it via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Right-clicking on a task**\ 
 Right-clicking a task will display the application-provided [Task Context Menu](task-context-menu) with more editing opportunities.

-----

### See Also

[Evidence Board Preferences Dialog](evidence-board-view-prefs-dialog)  
[Evidence Board > New Connection Dialog](evidence-board-view-new-conn-dialog)  
[Evidence Board > Modify Connection Dialog](evidence-board-view-mod-conn-dialog)  

[View Menu](view-menu)  
[Task Views](views)
