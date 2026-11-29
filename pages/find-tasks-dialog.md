# Find Tasks Dialog

([Menu Bar > Edit](edit-menu) > Find Tasks)

![find-tasks-dialog](/ToDoList_Help/images/screenshots/find-tasks-dialog.png)

-----

### Description

A tasklist can be searched for specific text or other data. The Find Tasks dialog allows for detailed definitions of queries which can then be saved and used later.

-----

### Toolbar

![find-tasks-bar-parts](/ToDoList_Help/images/screenshots/find-tasks-bar-parts.png)

1. Docks the Find Tasks Dialog to the left edge of the Main Application Window.\ 
  
2. Docks the Find Tasks Dialog to the right edge of the Main Application Window.\ 
  
3. Docks the Find Tasks Dialog to the bottom edge of the Main Application Window.\ 
  
4. Undocks the window (free-floating).\ 
  
5. Droplist showing the active named ruleset (or '-unnamed-'), and listing all other named rulesets.\ 
  
6. Clears all rules to begin a new ruleset.\ 
  
7. Saves the current ruleset to the specified name and adds it to the droplist.\ 
  
8. Deletes the named ruleset from the droplist.\ 
  
9. Adds a new rule (row) to the active ruleset.\ 
  
10. Deletes the rule (row) containing the currently selected cell.\ 
  
11. Moves the rule (row) containing the currently selected cell up one place.\ 
  
12. Moves the rule (row) containing the currently selected cell down one place.\ 
  
13. Executes the search to update the results.\ 
  
14. Opens this page

-----

### Input Fields

**Search**  
Specify whether to search just the active tasklist or all tasklists.

**Including**  
Specify whether or not to include:
* Completed tasks
* Filtered out tasks
* Parent tasks

**For tasks matching the following rules**  
A ruleset comprising one or more individual rules, or groups of rules, combined using the logical operators 'and' and 'or'.

* **Column 1**  
  * **Grouping**\ 
 The beginning or end of a subset of rules, which are evaluated separately before combining their results with other rules or groups.\ 
  
  * **Attribute**\ 
 A task attribute to be matched against a value.

* **Column 2**\ 
 The manner (operator) in which the attribute will be matched against a value. Disabled for groups.

* **Column 3**\ 
 The value to match against the task's attribute value. Disabled for groups.

* **Column 4**\ 
 How to combine the rule or group with subsequent rules.

-----

### Results

**Grid**  
Lists all tasks matching the current ruleset. Requires the search to have been executed since the last change.

* **Task**\ 
 Shows the title of the matching task\ 
  
* **What Matched**\ 
 Shows what matched (or didn't match) to justify its inclusion.\ 
  
* **Path**\ 
 The full path to the task within the tasklist hierarchy.\ 
  

**Apply as Filter**  
Applies the current ruleset as a filter to the active tasklist.

**Select All**  
Selects all matching tasks in the active tasklist.

-----

### See Also

[Edit Menu](edit-menu)  
[Filter Tasks Dialog](filter-tasks-dialog)  
[Filter Bar](filter-bar)
