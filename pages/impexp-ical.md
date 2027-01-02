# iCalendar Importer / Exporter

{% include_relative includes/under-construction-common.md %}

([Menu Bar > Tools](tools-menu) > Import/Export Tasks).

-----

### Description

Allows the importing and exporting of tasks in the [iCalendar Format](https://en.wikipedia.org/wiki/ICalendar), usable by 3rd-party apps including: [Microsoft Outlook](https://en.wikipedia.org/wiki/Microsoft_Outlook), [Google Calendar](https://en.wikipedia.org/wiki/Google_Calendar), [Apple Calendar](https://en.wikipedia.org/wiki/Calendar_(Apple)) and [Mozilla Thunderbird](https://en.wikipedia.org/wiki/Mozilla_Thunderbird).

-----

### Sample of the Format

```
BEGIN:VCALENDAR
PRODID:iCalExporter (c) AbstractSpoon 2009-22
VERSION:2.0
BEGIN:VEVENT
DTSTART;VALUE=DATE-TIME:20261028T000000
DTEND;VALUE=DATE-TIME:20261112T000000
DUE;VALUE=DATE-TIME:20261112T000000
SUMMARY:Subtasks
STATUS:
UID:3@D_CodeToDoList_9.2CoreToDoListUnicode_ReleaseResourcesExamplesIntrodu
 ction.ics.com
PERCENT:0
PRIORITY:2
CATEGORIES:
DESCRIPTION:Any task can become a subtask by dragging it onto another task 
 or by using the 'Move' menu to move it right one level.  Of course you can 
 also directly create it as a subtask via the 'New Task' menu or the appropr
 iate toolbar button.  Note: The behaviour of the default 'New Task/Subtask'
  toolbar buttons can be modified via the Preferences.
RELATED-TO;RELTYPE=PARENT:2@D_CodeToDoList_9.2CoreToDoListUnicode_ReleaseRe
 sourcesExamplesIntroduction.ics.com
END:VEVENT
```

### Importer

Imports all tasks of the ```VEVENT``` and ```VTODO``` types, and their extended attributes (see below).

-----

### Exporter

Exports tasks in one of three ways, depending on the requirements of the recipient 3rd-party application.

![export-ical-dialog](/ToDoList_Help/images/screenshots/export-ical-dialog.png)

**Export tasks as 'event' items**\
Exports tasks as ```VEVENT```. 

Also Stores:
* the 'Allocated To' attribute in the ```ATTENDEE``` field.
* the 'File Link' attribute in the ```ORGANIZER``` field if it is a ```mailto:``` address.
* The 'File Link' attribute in the ```URL``` field if it is not.

**Export tasks as 'to-do' items**\
Exports tasks as ```VTODO```. 

Also stores:
* the 'Allocated To' attribute in the ```DELEGATED-TO``` field.
* the 'Allocated By' attribute in the ```DELEGATED-FROM``` field.
* the 'File Link' attribute in the ```URL``` field.

**Export tasks as 'appointment' items**\
Exports tasks as ```VEVENT``` without any extended fields. This is the default shown in the sample above.

**OK**\
Closes the dialog and exports the tasks.

**Cancel**\
Closes the dialog without taking any action.

-----

### See Also

{% include_relative includes/impexp-see-also.md %}
