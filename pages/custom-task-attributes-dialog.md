# Custom Task Attributes Dialog

{% include_relative includes/under-construction-common.md %}

([Menu Bar > View](view-menu) > Custom Task Attributes).

![custom-attrib-dialog](/ToDoList_Help/images/screenshots/custom-attrib-dialog.png)

-----

### Description

Allows the creation of up to 64 additional user-defined attribute types for associating user-defined data with tasks.

-----

### Toolbar

![custom-attrib-toolbar-parts](/ToDoList_Help/images/screenshots/custom-attrib-toolbar-parts.png)

1. Shows the full path to the active tasklist (Read-only).
2. Creates a new custom attribute definition (row) and begins an edit of the attribute label.
3. Edits the label of the selected custom attribute (row).
4. Deletes an custom attribute and removes its row.
5. Moves the selected custom attribute (row) up one place.
6. Moves the selected custom attribute (row) down one place.

-----

### Related Fields

**Grid**\
Lists the current custom attributes with a summary of basic information.

![custom-attrib-grid-header](/ToDoList_Help/images/screenshots/custom-attrib-grid-header.png)

* **Attribute Label Column**\
Specifies the label which will be used to identify the custom attribute in the [Attribute Editor](attrib-editor).\
\
The checkbox alongside the label allows attributes to be hidden in the user-interface without having to delete them. 

* **Data Type Column** \
Displays the [data-type](#data-type) of the attribute column.

* **Column Title Column**\
Displays the [column title](#column-title) associated with the custom attribute.

* **Alignment Column**\
Displays the [alignment](#alignment) of column values for the custom attribute.

* **Features Column**\
Displays the enabled [features](#features) for the custom attribute.

* **List Type Column**\
Displays the [list type](#list-type) assigned to the custom attribute.

* **`<value>`/64 attributes remaining**\
Indicates how many more custom attributes can be created before the limit is reached.

**Attribute Details**

* **Unique ID**\
Specifies a text value with which to uniquely identify he custom attribute, both within the application code and when referencing custom attributes in [User Defined-Tools](user-defined-tools).\
\
**Note**: The field remains editable until the dialog is closed for the first time, after which the field becomes read-only.

* **<a id="data-type">Data Type</a>**\
Currently supported types:

  * **Calculation**\
  Specifies that the values displayed in [Task View](views) columns (and elsewhere in the application) be calculated by combining values of other attributes (both built-in and custom) with either a fixed scalar value (a number) or the value of another attribute (both built-in and custom).
\
![custom-attrib-calc-type](/ToDoList_Help/images/screenshots/custom-attrib-calc-type.png)

    * **1st Attribute**\
      // TODO

    * **Operation**\
      // TODO

    * **2nd Attribute**\
      // TODO

    * **Value**\
      // TODO

    * **Result Type**\
      // TODO

  * **Checkbox**\
  Specifies a simple `<On/Off>` value. This type is edited in the [Attribute Editor](attrib-editor) using a checkbox. It is also displayed in the [Task Tree](tree-view) and [List View](list-view) as a checkbox, which is clickable.

  * **Date**\
  Specifies a date value. This type is edited in the [Attribute Editor](attrib-editor) using a date-dropdown. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value similar to built-in date types eg. 'Start Date'.

  * **Decimal**\
  Specifies a numeric type <ins>with a fractional component</ins>. This type is edited in the [Attribute Editor](attrib-editor) using a field accepting only numbers and a decimal point. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value, similar to built-in decimal types eg. 'Cost'.

  * **File Link**\
  Specifies a text type capable of storing a file-path or URI. This type is edited in the [Attribute Editor](attrib-editor) using a field with browse-capabilities. It is displayed in the [Task Tree](tree-view) and [List View](list-view) using the icon registered in Windows for handling the file type, similar to the built-in 'File Link' field. This type only supports a single file-path.

  * **Fraction**\
  Specifies a numeric type comprising a numerator and denominator. This type is edited in the [Attribute Editor](attrib-editor) using a field accepting only numbers and a forward slash (/). It is displayed in the [Task Tree](tree-view) and [List View](list-view) using its text representation. When used in a calculation it is converted to a decimal type.

  * **Icon**\
  Specifies an icon type. // TODO 

  * **Integer**\
  Specifies a numeric type <ins>without a fractional component</ins>. This type is edited in the [Attribute Editor](attrib-editor) using a field accepting only numbers. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value, similar to built-in integer types eg. 'Risk'.

  * **Text**\
  Specifies a 'free-form' text value. This type is edited in the [Attribute Editor](attrib-editor) using a field <ins>without any restrictions</ins>. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as-is without modification.

  * **Time Period**\
  Specifies a numeric type comprising a decimal value together with a time-unit (Minutes, Hours, Days, etc). This type is edited in the [Attribute Editor](attrib-editor) using a field accepting only numbers and a decimal point, together with a button for time-units selection. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value similar to built-in time-period types eg. 'Time Estimate'.

* **<a id="column-title">Column Title</a>**\
Specifies an optional (possibly more compact) column title for use in the [Task Tree](tree-view) and [List View](list-view).

* **<a id="alignment">Alignment</a>**\
Specifies the alignment of values in the [Task Tree](tree-view) and [List View](list-view) columns.

* **<a id="features">Features</a>**\
Specifies a selection of optional behaviours to apply to the custom attribute.

// TODO

**<a id="list-type">List Type</a>**\
// TODO

![custom-attrib-list-type](/ToDoList_Help/images/screenshots/custom-attrib-list-type.png)

  * **Not a list**\
  Specifies that the [Attribute Editor](attrib-editor) display only a simple edit field without a droplist.
  
  * **Fixed Data, Single Selection**\
  Specifies that the [Attribute Editor](attrib-editor) display a read-only droplist of [default values](#default-data) from which <ins>only one</ins> value may be chosen.
  
  * **Fixed Data, Multi-Selection**\
  Specifies that the [Attribute Editor](attrib-editor) display a read-only droplist of [default values](#default-data) from which <ins>one or more</ins> values may be chosen.

  * **Dynamic Data, Single Selection**\
  Specifies that the [Attribute Editor](attrib-editor) displays a droplist of values from which <ins>only one</ins> value may be chosen, together with an edit field for adding new values.

  * **Dynamic Data, Multi-Selection**\
Specifies that the [Attribute Editor](attrib-editor) display a droplist of values from which <ins>one or more</ins> values may be chosen, together with an edit field for adding new values.

**<a id="default-data">Default Data</a>**\
Specifies a list of default values with which to populate the corresponding droplist in the [Attribute Editor](attrib-editor).

**Note**: For 'Fixed Data' lists this is the only way to populate the list. 

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)\
Opens this page.

**Import...**\
Allows the importing of all custom attribute definitions from another tasklist.\
// TODO

**OK**\
Closes the dialog and updates the Custom Attributes.

**Cancel**\
Closes the dialog without taking any action.

-----

### See Also

[Custom Attributes](custom-attributes)
