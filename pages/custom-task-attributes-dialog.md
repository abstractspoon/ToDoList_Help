# Custom Task Attributes Dialog

([Menu Bar > View](view-menu) > Custom Task Attributes).

![custom-attrib-dialog](/ToDoList_Help/images/screenshots/custom-attrib-dialog.png)

-----

### Description

Allows the creation of up to 64 additional user-defined attribute types for associating user-defined data with tasks.

-----

### Toolbar

![custom-attrib-toolbar-parts](/ToDoList_Help/images/screenshots/custom-attrib-toolbar-parts.png)

1. Creates a new custom attribute definition (row) and begins an edit of the attribute label.
2. Edits the label of the selected custom attribute (row).
3. Deletes an custom attribute and removes its row.
4. Moves the selected custom attribute (row) up one place.
5. Moves the selected custom attribute (row) down one place.

-----

### Related Fields

**Grid**\
Lists the current custom attributes with a summary of basic information.

![custom-attrib-grid-header](/ToDoList_Help/images/screenshots/custom-attrib-grid-header.png)

* **Attribute Label Column**\
The label which will be used to identify the custom attribute in the [Attribute Editor](ui-attrib-editor).\
\
The checkbox alongside the label allows attributes to be hidden in the user-interface without having to delete them. 

* **Data Type Column**\
The [data-type](#data-type) of the attribute column.

* **Column Title Column**\
The [column title](#column-title) associated with the custom attribute.

* **Alignment Column**\
The horizontal [alignment](#alignment) of values.

* **Features Column**\
The enabled [features](#features) for the custom attribute.

* **List Type Column**\
The [list type](#list-type) assigned to the custom attribute.

* **`<value>`/64 attributes remaining**\
Indicates how many more custom attributes can be created before the limit is reached.

**Attribute Details**

* **Unique ID**\
A text value used to uniquely identify the custom attribute, both within the application code and when referencing custom attributes in [User Defined-Tools](user-defined-tools).

> **Note**\
> This field remains editable until the dialog is closed for the first time, after which the field becomes read-only.

* **Data Type** <a id="data-type"/>\
One of the following types:

  * [Calculation](#calc-type)
  * [Checkbox](custom-attributes#check)
  * [Date](custom-attributes#date)
  * [Decimal](custom-attributes#decimal)
  * [File Link](custom-attributes#file)
  * [Fraction](custom-attributes#fraction)
  * [Icon](custom-attributes#icon)
  * [Integer](custom-attributes#integer)
  * [Text](custom-attributes#text)
  * [Time Period](custom-attributes#time)
  
* **Column Title** <a id="column-title"/>\
An optional (possibly more compact) column title for use in the [Task Tree](tree-view) and [List View](list-view).

* **Alignment** <a id="alignment"/>\
The alignment of values in the [Task Tree](tree-view) and [List View](list-view) columns.

* **Features** <a id="features"/>\
[Optional behaviours](custom-attributes#features) to apply to the custom attribute.

* **List Type** <a id="list-type"/>\
One of the following styles:

  * Not a list
  * [Fixed Data, Single Selection](custom-attributes#fixed-single)
  * [Fixed Data, Multi-Selection](custom-attributes#fixed-multi)
  * [Dynamic Data, Single Selection](custom-attributes#dynamic-single)
  * [Dynamic Data, Multi-Selection](custom-attributes#dynamic-multi)
 
> **Note**\
> Only the following data types can be defined as lists: [Decimal](custom-attributes#decimal), [Fraction](custom-attributes#fraction), [Integer](custom-attributes#integer), and [Text](custom-attributes#text).

* **Default Data** <a id="default-data"/>\
A list of default values, delimited by `<Enter>`, which populate the corresponding droplist in the [Attribute Editor](ui-attrib-editor).

> **Note**\
> For 'Fixed Data' lists this is the only way to populate the list. 

* **Calculation Type** <a id="calc-type"/> [(more information)](custom-attributes#calculations)
   
  ![custom-attrib-calc-type](/ToDoList_Help/images/screenshots/custom-attrib-calc-type.png)

  * **1st Attribute**\
      A built-in attribute or an existing custom attribute.

  * **Operation**\
      The operation to perform: Add, Subtract, Multiply, or Divide.

  * **2nd Attribute**\
      Another built-in attribute or an existing custom attribute, [compatible with the 1st attribute and operator](custom-attributes#attrib-compat).

  * **Value**\
      A decimal number as an alternative to an attribute value.

  * **Result Type**\
      The resulting data-type, so there's no confusion. (Read-only)
-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)\
Opens this page.

**Import...**\
Imports all custom attribute definitions from another tasklist.

**OK**\
Closes the dialog and updates the Custom Attributes.

**Cancel**\
Closes the dialog without taking any action.

-----

### See Also

[Custom Attributes](custom-attributes)
