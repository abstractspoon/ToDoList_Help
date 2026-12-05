**Show**

![default_filters](/ToDoList_Help/images/screenshots/default_filters.png)

* **Default Filters**\
Filters built into the core application. These can be hidden in the [Preferences](/ToDoList_Help/pages/user-interface-gen-prefs#filtering).

  * **All Tasks**\
  Displays all tasks in the tasklist, except those influenced by the [Options](#options) droplist.
  
  * **Incomplete Tasks**\
  Displays only those tasks <ins>not</inc> marked as 'Completed' or defined as 'Completed' in the [Preferences](/ToDoList_Help/pages/user-interface-task-prefs#task_completion).
  
  * **Completed Tasks**\
  Displays those tasks marked as 'Completed' or defined as 'Completed' in the [Preferences](/ToDoList_Help/pages/user-interface-task-prefs#task_completion).
  
  * **Flagged Tasks**\
  Displays those tasks which have their 'Flag' attribute set.
  
  * **Selected Tasks**\
  Displays only those tasks selected at the time of applying the filter.
  
  * **Recently Modified**\
  Displays those tasks modified within a period specified in the [Preferences](/ToDoList_Help/pages/task-calcs-prefs#task_completion).
  
  * **Locked Tasks**\
  Displays those tasks which have their 'Lock' attribute set or are defined as 'Locked' in the [Preferences](/ToDoList_Help/pages/task-calcs-prefs#task_completion).
  
* **Find Tasks Filters**\
Lists all filters created from [Find Tasks Dialog](find-tasks-dialog#results) searches.

**Title**\
Matches any task having the specified text somewhere in its title. eg. Typing 'fix' would match with 'fix', 'suffix', 'fixed' and 'fixing'.

**Note**: You can also have this text matched against a task's comments or indeed any text attribute via the [Filtering Preferences](/ToDoList_Help/pages/user-interface-gen-prefs).

**Started/Due By**\
Matches any task whose Start/Due Date falls *on or before* the specified date.

* Matching tasks against '\<any date\>'. This is the default.
* Matching tasks against a specific date, eg. '10 June 2016'.
* Matching tasks against a relative date, eg. 'Next 7 days'.\
You can also specify a negative value here meaning 'previous' days.
* Matching tasks against a pre-defined date, eg. 'End of Next Month'.
* Matching only those tasks having '\<no date\>' at all.

**Above Priority**\
Matches any task whose Priority attribute *greater than or equal to* the specified value.

**Note**: The exception is `<none>`, which specifically matches tasks with no assigned Priority.

**Above Risk**\
Matches any task whose Risk attribute if *greater than or equal to* the specified value.

**Note**: The exception is `<none>`, which specifically matches tasks with no assigned Risk.

**Allocated To**
Matches any task whose 'Allocated To' matches any or all of the specified people.

**Note**: See the [Options](#options) droplist for changing how multiple selected values are matched against tasks.

**Allocated By**\
Matches any task whose 'Allocated By' matches <ins>any</ins> of the specified people.

**Status**\
Matches any task whose 'Status' matches <ins>any</ins> of the specified values.

**Category**\
Matches any task whose 'Categories' match any or all of the specified values.

**Note**: See the [Options](#options) droplist for changing how multiple selected values are matched against tasks.

**Versions**\
Matches any task whose 'Version' matches **any** of the specified values.

**Tags**\
Matches any task whose 'Tags' match one or all of the specified values.

**Note**: See the [Options](#options) droplist for changing how multiple selected values are matched against tasks.

<a id="options" style="text-decoration:none">**Options**</a>\
Provides options for fine-tuning the filter algorithms.

* **Any category/person/tag can match**\
When enabled, the filtering matches those tasks having <ins>any one of</ins> the specified values. This will typically generate more matches.\
\
When disabled, the filtering matches only those tasks having <ins>all of the</ins> specified values. This will typically generate fewer matches.

* **Hide collapsed tasks (List View)**\
This option allows the List View to hide any tasks which are hidden in the Tree View by virtue of having their parent tasks collapsed.

* **Hide completed tasks**\
This is an alternative to using the 'Show: B) Incomplete Tasks' described above especially when you want to use a different filter the 'Show' droplist.

* **Hide parent tasks (List View)**\
This option causes the List View to only display tasks which have no subtasks themselves ie. 'Leaf' tasks. Useful if you only use parent tasks as 'containers'.

* **Show all subtasks**\
By default, filtering operates on parent tasks and subtasks equally, however deep your task hierarchy reaches. This options causes the matching to display all subtasks for any parent task that matches, regardless of whether or not the subtasks themselves match.
