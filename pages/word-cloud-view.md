# Word Cloud View

{% include_relative includes/under-construction-common.md %}

![word-cloud-view](/ToDoList_Help/images/screenshots/word-cloud-view.png)

-----

### Description

Presents task attribute values in the form of a [word-cloud](https://en.wikipedia.org/wiki/Tag_cloud).

Supports:
* [Direct editing of task titles](#task-matches-list).
* [Direct editing of task icons](#task-matches-list).
* Completion checkboxes.
* Indirect editing of other attributes via the [Task Context Menu](task-context-menu).

Does not support:
* Multiple-selection.
* Editing the task hierarchy.

-----

### Toolbar

![word-cloud-view-bar-parts](/ToDoList_Help/images/screenshots/word-cloud-view-bar-parts.png)\

1. **Attribute to 'Track'**\
Specifies the task attribute from which to build the cloud.

2. **Colour Scheme**\
Lists a range of pre-defined colour schemes whith which to colour the view.

3. **Style**\
Displays the cloud in the classic 'Spiral' style, or an alternative 'Typewriter' style.

4. **Ignore Selected Word**\
Adds the currently selected word to a user-defined list of words to be excluded from the cloud.

5. **Edit Ignore List**\
Opens the [Edit Ignore List Dialog](word-cloud-view-edit-ignore-dialog) for editing the list of previously excluded words.

6. **Online Help**\
Opens this page.

-----

### Word Cloud Operations

**Single-clicking a word**\
Selects the word and updates the 'Task Matches List' to show those tasks containing the selected word.

**Double-clicking a word**\
Same effect as single-clicking.

**Right-clicking a word**\
Right-clicking a words displays the following context menu:

![word-cloud-view-word-context-menu](/ToDoList_Help/images/screenshots/word-cloud-view-word-context-menu.png)

* **Ignore '`<word>`'**\
  Adds the selected word to the user-defined 'Ignore List' and removes it from the view.

* **Edit Ignore List**\
  5. **Edit Ignore List**\
Opens the [Edit Ignore List Dialog](word-cloud-view-edit-ignore-dialog) for editing the list of excluded words.

-----

### Task Matches List Operations

**Single-clicking a task's icon**\
Clicking the icon will display the [Select Task Icon Dialog](select-task-icon-dialog) just as if you had accessed it so via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Double-clicking a task**\
Double-clicking a task begins and edit of the task's title, just as if you had accessed it via the [Menu Bar](ui-menubar), [Attribute Editor](ui-attrib-editor) or [Task Context Menu](task-context-menu).

**Right-clicking a task**\
Right-clicking a task displays the application-provided [Task Context Menu](task-context-menu).

-----

### See Also

[Word Cloud > Edit Ignore List Dialog](word-cloud-view-edit-ignore-dialog)\

[View Menu](view-menu)\
[Task Views](views)
