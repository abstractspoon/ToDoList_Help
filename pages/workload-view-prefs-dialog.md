# Workload Preferences Dialog

{% include_relative includes/under-construction-common.md %}

![workload-view-prefs-dialog](/ToDoList_Help/images/screenshots/workload-view-prefs-dialog.png)

-----

### Description

Provides options for configuring the [Workload View](workload-view).

-----

### Related Fields

**Column Visibility**\
Specifies which columns to show in the left hand pane (tree part) after the task title.

**Allocations**

* **Use 'Time Estimate' in preference to 'Duration' when calculating allocations**\
  Uses the actual 'Time Estimate' for the task in place of the number of working days between the 'Start' and 'Due' dates.

* **Auto-calculate missing allocations**\
Automatically calculates allocations where none have been explicitly provided in the [Edit Allocations Dialog](workload-view-edit-alloc-dialog). Mutually exclusive with the next option.

* **Recalculate allocations when the 'Time Estimate' or 'Duration' changes**\
Updates any auto-calculated allocations when a task's 'Time Estimate', 'Start Date', or 'Due Date' has been modified. Otherwise the originally calculated allocations remain fixed. Mutually exclusive with the previous option.

  * **Adjust allocations equally**\
Splits the difference in 'Time Estimate' or 'Duration' equally between all persons allocated to the task.

  * **Adjust allocations in proportion to their existing values**\
Splits the difference in 'Time Estimate' or 'Duration' in proportion to the allocation already assigned to each person.

* **Include tasks without dates in calculations for 'Current Period'**\
Specifies whether tasks having no date range should be included or excluded from the totals displayed for the 'Current Period'. Including will tend to overestimate the workload, whilst excluding will tend to underestimate the workload.

* **Enable 'Overload' display**\
Specifies a region of the graph where a person's allocation percentage is <ins>greater than</ins> the specified threshold value.

* **Enable 'Underload' display**\
Specifies a region of the graph where a person's allocation percentage is <ins>less than</ins> the specified threshold value.

* **'Overlapping' tasks colour**\
Highlights tasks where the associated person is working on at least one other task overlapping in time.

-----

### Other Fields

![help](/ToDoList_Help/images/buttons/help.png)\
Opens this page.

**OK**\
Closes the dialog and updates the [Workload View](workload-view).

**Cancel**\
Closes the dialog without taking any action.

-----

### See Also

[Workload View](workload-view)\
[Workload > Edit Allocations Dialog](workload-view-edit-alloc-dialog)

[View Menu](view-menu)\
[Task Views](views)
