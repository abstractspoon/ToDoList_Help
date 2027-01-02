# FreeMind Importer / Exporter

{% include_relative includes/under-construction-common.md %}

([Menu Bar > Tools](tools-menu) > Import/Export Tasks).

-----

### Description

Allows importing and exporting of tasks to [Freemind](https://en.wikipedia.org/wiki/FreeMind), an open-source mind-mapping application.

> **Note**\
> Whilst FreeMind is no longer in active development it is still [freely available](https://freemind.sourceforge.io/wiki/index.php/Main_Page), and has been succeeded by [Freeplane](https://en.wikipedia.org/wiki/Freeplane).

-----

### Format Sample

By default, the FreeMind format only stores what is required by the core app, which excludes most of the built-in tasks attributes provided by ToDoList. However it is able to support custom attributes which allows all of ToDoList's attributes to imported and exported.

**Default**
```
<map version="0.9.0">
<node TEXT="Sample Tasklist (7/11/2026)" DATE="7/11/2026">
<hook NAME="accessories/plugins/AutomaticLayout.properties"/>
<attribute_registry SHOW_ATTRIBUTES="hide"/>
<node TEXT="&#65;&#32;&#84;&#97;&#115;&#107;&#32;&#99;&#97;&#110;&#32;" 
      MODIFIED="1793353407000" 
      CREATED="1446037200000" 
      BACKGROUND_COLOR="" 
      ID="" 
      POSITION="right">
<icon BUILTIN="full-2"/>
<attribute NAME="TaskID" VALUE="2"/>
<node TEXT="&#83;&#117;&#98;&#116;&#97;&#115;&#107;&#115;" 
      MODIFIED="1983255561000" 
      CREATED="1446037200000" 
      BACKGROUND_COLOR="" 
      ID="">
<icon BUILTIN="full-2"/>
...
```

**ToDoList Extended**
```
<attribute NAME="TaskID" VALUE="3"/>
<attribute NAME="TaskAllocatedBy" VALUE=""/>
<attribute NAME="TaskStatus" VALUE=""/>
<attribute NAME="TaskFileReferencePath" VALUE=""/>
<attribute NAME="TaskColor" VALUE="10544896"/>
<attribute NAME="TaskPriority" VALUE="2"/>
<attribute NAME="TaskRisk" VALUE="8"/>
<attribute NAME="TaskPercentDone" VALUE="0"/>
<attribute NAME="TaskPosition" VALUE="0"/>
<attribute NAME="TaskFlag" VALUE="0"/>
<attribute NAME="TaskCreatedBy" VALUE=""/>
<attribute NAME="TaskExternalID" VALUE=""/>
<attribute NAME="TaskCost" VALUE="0"/>
<attribute NAME="TaskVersion" VALUE=""/>
<attribute NAME="TaskDoneDate" VALUE=""/>
<attribute NAME="TaskDueDate" VALUE="11/11/2026"/>
<attribute NAME="TaskStartDate" VALUE="28/10/2026"/>
<attribute NAME="TaskTimeEstimate" VALUE="15.00000000"/>
<attribute NAME="TaskTimeEstUnits" VALUE="68"/>
<attribute NAME="TaskTimeSpent" VALUE="0.00000000"/>
<attribute NAME="TaskTimeSpentUnits" VALUE="77"/>
```

-----

### Importer

When importing from a mind-map created in FreeMind tasks will be initialised to the defaults specified in the [Preferences](task-defaults-prefs).

When importing from a mind-map previously exported from ToDoList all task attribute values will be restored.

-----

### Exporter

Exports tasks in the extended format shown above so that a subsequent import will preserve all task attribute values.

-----

### See Also

{% include_relative includes/impexp-see-also.md %}
