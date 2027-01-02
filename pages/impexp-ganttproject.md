# GanttProject Importer / Exporter

{% include_relative includes/under-construction-common.md %}

([Menu Bar > Tools](tools-menu) > Import/Export Tasks).

-----

### Description

Allows importing and exporting of tasks to [GanttProject](https://en.wikipedia.org/wiki/GanttProject), an open-source project-management application.

-----

### Format Sample

```
<?xml version="1.0"?>
<project allocations="">
<tasks>
<task id="1" 
      name="A Task can contain..." 
      color="#00E43F" 
      start="2026-10-28" 
      duration="13" 
      complete="0" 
      priority="0">

      <task id="2" 
            name="Subtasks" 
            color="#00E7A0" 
            start="2026-10-28" 
            duration="11" 
            complete="0" 
            priority="0">
            <depend id="4" type="2" hardness="Strong"/>
      </task>
</task>
...
```

-----

### Importer

Imports all tasks in the GanttProject file, mapping GanttProject's native attributes to the equivalent ToDoList attribute. Any ToDoList attribute not impacted by the process (eg.Cost) is initialised to the defaults specified in the [Preferences](task-defaults-prefs).

> **Note**\
> When importing a previously exported tasklist which has since been modified in GanntProject, consider using one of the [Import Tasks > Merge](import-tasks-dialog#import-to-fields) options to update the original tasklist. 

-----

### Exporter

Exports all specified tasks, mapping ToDoList's native attributes to the equivalent GanttProject attribute. ToDoList attribute which cannot be mapped are not exported (eg. Cost).

-----

### See Also

{% include_relative includes/impexp-see-also.md %}
