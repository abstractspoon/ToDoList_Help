# Custom Attributes

### Description

Custom attributes offer a way to extend the [built-in range of task attributes](task-attributes) with up to 64 additional user-defined types.

Beyond the constraints offered by the specific [data-types](data-types) offered, there are no other restrictions on what the attributes may be used for, or what data they may contain. 

-----

### Data Types

**Calculation** <a id="calc"/>\
A value calculated by combining values of other attributes. [See below](#calculation) for more detail.

This type is displayed as read-only in the [Attribute Editor](ui-attrib-editor). It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a value formatted according to the [type of the end result].

**Checkbox** <a id="check"/>\
A simple `<On/Off>` value. 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a checkbox. It is also displayed in the [Task Tree](tree-view) and [List View](list-view) as a checkbox, which is clickable.

**Date** <a id="date"/>\
Specifies a date value. 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a date-dropdown. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value similar to built-in date types eg. 'Start Date'.

**Decimal** <a id="decimal"/>\
A numeric type <ins>with a fractional component</ins>. 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a field accepting only numbers and a decimal point. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value, similar to built-in decimal types eg. 'Cost'.

**File Link** <a id="file"/>\
A text type containing a file-path or web-link (URI). 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a field with browse-capabilities. It is displayed in the [Task Tree](tree-view) and [List View](list-view) using the icon registered in Windows for handling the file type, similar to the built-in 'File Link' field. This type only supports a single file-path.

**Fraction** <a id="fraction"/>\
A numeric type comprising a numerator and denominator. 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a field accepting only numbers and a forward slash (/). It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted [decimal value](#decimal).

**Icon** <a id="icon"/>\
A text type comprising an icon ID and an optional label. 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a simple text field together with a browse button which opens the [Select Task Icon Dialog](select-task-icon-dialog). It is displayed in the [Task Tree](tree-view) and [List View](list-view) as-is.

**Integer** <a id="integer"/>\
A numeric type <ins>without a fractional component</ins>.

This type is edited in the [Attribute Editor](ui-attrib-editor) using a field accepting only numbers. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value, similar to built-in integer types eg. 'Risk'.

**Text** <a id="text"/>\
A 'free-form' text value. 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a field <ins>without any restrictions</ins>. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as-is without modification.

**Time Period** <a id="time"/>\
A numeric type comprising a decimal value together with a time-unit (Minutes, Hours, Days, etc). 

This type is edited in the [Attribute Editor](ui-attrib-editor) using a field accepting only numbers and a decimal point, together with a button for time-units selection. It is displayed in the [Task Tree](tree-view) and [List View](list-view) as a formatted value similar to built-in time-period types eg. 'Time Estimate'.

-----

### List Types
Attributes which are represented by a discrete set of values (like 'Category' or 'Risk') can be defined as 'List Types', which instructs the [Attribute Editor](ui-ui-attrib-editor) to display a droplist of values during editing.

**Note**: Only the following data types can be defined as lists: [Decimal](#decimal), [Fraction](#fraction), [Integer](#integer), and [Text](#text).

The available list types are:

**Fixed Data, Single Selection** <a id="fixed-single"/>\
Instructs the [Attribute Editor](ui-attrib-editor) to display a read-only droplist of values from which <ins>only one</ins> value may be chosen.

**Fixed Data, Multi-Selection** <a id="fixed-multi"/>\
Instructs that the [Attribute Editor](ui-attrib-editor) to display a read-only droplist of values from which <ins>one or more</ins> values may be chosen.

**Dynamic Data, Single Selection** <a id="dynamic-single"/>\
Instructs the [Attribute Editor](ui-attrib-editor) to display:
* A droplist of values from which <ins>only one</ins> value may be chosen.
* An edit field which can be used both to add new values and search for existing values.

**Dynamic Data, Multi-Selection** <a id="dynamic-multi"/>\
Instructs the [Attribute Editor](ui-attrib-editor) to display:
* A droplist of values from which <ins>one or more</ins> values may be chosen
* An edit field which can be used both to add new values and search for existing values.

-----

### Features
These are 'optional extras' which modify how values are edited in the  in the [Attribute Editor](ui-attrib-editor), and/or how values appear in the [Task Tree](tree-view) and [List View](list-view). The availability varies according to the specified data type.

| Feature      | Applies To    |  Description                               |
| ---          | ---           |  ---                                       |
| Accumulated  | [Decimal](#decimal), [Integer](#integer), [Time Period](#time) and [Calculation](#calc) | Parent tasks display the sum of all their subtasks' values. | 
| Display as percentage | [Fraction](#fraction) only | Converts values to a percentage value for display. | 
| Exclude blank list item | All [list types](#list-types) | Excludes blank items from the droplist when editing. | 
| Filterable   | [Date](#date) and all [List types](#list-types) | Includes the attribute in the [Filter Bar](filter bar). | 
| Hide zero values | [Decimal](#decimal), [Fraction](#fraction), [Integer](#integer), and [Calculation](#calc) | Hides  | 
| Inheritable  | All data types <ins>except</ins> [Calculation](#calc) | Subtasks inherit their parent's value whenever it changes. | 
| Minimum      | [Date](#date), [Decimal](#decimal), [Fraction](#fraction), [Integer](#integer), [Time Period](#time), and [Calculation](#calc) | Parent tasks display the minimum (or earliest) of their subtasks' values. | 
| Maximum      | [Date](#date), [Decimal](#decimal), [Fraction](#fraction), [Integer](#integer), [Time Period](#time), and [Calculation](#calc) | Parent tasks display the maximum (or latest) of their subtasks' values.  | 
| One decimal place | [Decimal](#decimal), [Fraction](#fraction), and [Calculation](#calc) | Displays values to one decimal place only.
| Show time    | [Date](#date) only | Enables a 'Time of Day' droplist in the [Attribute Editor](ui-attrib-editor), and includes the time in the [Task Tree](tree-view) and [List View](list-view). | 
| Sortable     | All data types | Includes the attribute in the [Sort Menu](sort-menu). | 

<!-- No divider needed because the table provides one -->

### Calculations

The [Calculation](#calc) data-type combines the value of one numeric task attribute (either built-in or custom) with either a fixed scalar value (a number) or the value of another task attribute (either built-in or custom), using one of the four basic operators: Add (+), Subtract (-), Multiply (*), Divide(/) to produce a result. 

The following built-in attributes can be used in calculations:

* Creation Date
* Start Date
* Due date
* Completion Date
* Last Modified Date
* Cost (as [Decimal](#decimal))
* Percent Completion (as [Integer](#integer))
* Priority (as [Integer](#integer))
* Risk (as [Integer](#integer))
* Time Spent
* Time Estimate

The following custom attribute types can be used in calculations:

* Decimal
* Fraction (as [Decimal](#decimal))
* Integer
* Date
* Time Period

Since not all attribute-type combinations will produce meaningful results (eg. Adding two dates), only the following combinations of operands and operators are allowed:

| 1st Operand Type | 2nd Operand Type | Operators   | Result Type  |
| ----             | -----            | -----       | -----        |
| Integer          | Integer          | +, -, *, /  | Integer      |
|                  | Decimal          | +, -, *, /  | Decimal      |
|                  | Fraction         | +, -, *, /  | Decimal      |
| Decimal          | Integer          | +, -, *, /  | Decimal      |
|                  | Decimal          | +, -, *, /  | Decimal      |
|                  | Fraction         | +, -, *, /  | Decimal      |
| Fraction         | Integer          | +, -, *, /  | Decimal      |
|                  | Decimal          | +, -, *, /  | Decimal      |
|                  | Fraction         | +, -, *, /  | Decimal      |
| Date             | Integer          | +, -        | Date         |
|                  | Decimal          | +, -        | Date         |
|                  | Fraction         | +, -        | Date         |
|                  | Date             | -           | Time Period  |
|                  | Time Period      | +, -        | Date         |
| Time Period      | Integer          | +, -, *, /  | Time Period  |
|                  | Decimal          | +, -, *, /  | Time Period  |
|                  | Fraction         | +, -, *, /  | Time Period  |
|                  | Time Period      | +, -        | Time Period  |
|                  | Time Period      | /           | Decimal      |

<!-- No divider needed because the table provides one -->

### See Also

[Custom Task Attribute Dialog](custom-task-attributes-dialog)\
[Task Attributes](task-attributes)\
[Attribute Editor](ui-attrib-editor)\
[Task Tree](tree-view)\
[List View](list-view)\
[Sort Menu](sort-menu)\
[Filter Bar](filter-bar)

