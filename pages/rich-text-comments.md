# Rich Text Comments

![rich-text-comments](/ToDoList_Help/images/screenshots/rich-text-comments.png)

-----

### Description

This comments type presents as an advanced text editor, and stores comments in [Rich Text Format](https://en.wikipedia.org/wiki/Rich_Text_Format), also used by the [Microsoft WordPad](https://en.wikipedia.org/wiki/WordPad) application.

> **Note**\
> This plugin is based on excellent work by Johan Rosengren and Iain Clarke, originally published on [CodeProject](https://en.wikipedia.org/wiki/CodeProject).


-----

### Toolbar

> **Note**\
> Detailed descriptions of the most common word-processing features have been omitted.

![rich-text-comments-toolbar-parts](/ToDoList_Help/images/screenshots/rich-text-comments-toolbar-parts.png)

1. Opens the [Insert Table Dialog](rich-text-comments-table-dialog).
2. Changes the foreground colour of the currently selected text. Click the drop-arrow to change the colour.
3. Changes the background colour of the currently selected text.Click the drop-arrow to change the colour.
4. 'Locks' the colours so that they are not modified when the text selection changes.
5. Pastes the attributes of the most recently copied text on to the currently selected text.
6. Enables word-wrap, and hides the horizontal scrollbar.
7. Enables inline spell-checking (red squiggles beneath mis-spelt words).
8. [Preferences Dialog](rich-text-comments-prefs-dialog)
9. Opens this page.

-----

### Ruler

Shows the position of all tabstops and allows their repositioning.\

![rich-text-comments-ruler](/ToDoList_Help/images/screenshots/rich-text-comments-ruler.png)
-----

### Context Menu

See [Rich Text Comments > Context Menu](rich-text-comments-context-menu) for more information.

-----

### Inserting Files and Images

Use any of the following methods to insert a file or image into comments:

* 'Copy and Paste' one or more files from Windows Explorer (`<Ctrl+C>`, `<Ctrl+V>`).
* 'Drag and Drop' one or more file(s) directly from Windows Explorer.
* Right-click and select 'Insert File Link' from the [Context Menu](#context-menu).

> **Note**\
> For security reasons it is not possible to embed executable files.

> **Note**\
> To resize an image, as with images anywhere else, use the "handles" (small square) around the image border or on the corners. This may not always work as expected for larger images.

> **Note**\
> The placeholder shortcut for a file added into a comment is resizable and may not show the entire filename without resizing. The icon is the current application assigned to that file type. The shortcut placeholder is actually an image which includes the icon and text - it is not an icon with separate text. If this shortcut image is resized by dragging on the border handles, the icon and text are subject to resizing, perhaps undesirably.

> **Note**\
> When right-clicking on an image, shortcut, or file, the context menu displayed is actually for the entire comments area and not just for the object clicked. So for example, if you select Preferences, the choice here is to set the default for all future file objects, not to set the preference for the currently selected object. However, to remove an object, right click and select Delete.

> **Note**\
> While drag/drop and copy/paste of file folders is supported, the result is a link to the source, not a folder icon and not a copy of all of the contained files.

-----

### Features Common to All Comments Formats

{% include_relative includes/task-comments-common.md %}

-----

### See Also

[Rich Text Comments Preferences Dialog](rich-text-comments-prefs-dialog)\
[Rich Text Comments > Create Link to File Dialog](rich-text-comments-link-choice-dialog)\
[Rich Text Comments > Context Menu](rich-text-comments-context-menu)\
[Rich Text Comments > Find in Comments Dialog](rich-text-comments-find-dialog)\
[Rich Text Comments > Insert Table Dialog](rich-text-comments-table-dialog)\
[Rich Text Comments > Replace in Comments Dialog](rich-text-comments-replace-dialog)\

{% include_relative includes/task-comments-see-also.md %}
