# Export to PartKeepr project
In the config section of the tool it required to set the id of an existing project.
```
[Database.References.ExportProjectID]
ID = -1
```
To find such an id, it is possible to use the Report PartKeepr projects task.

When the script is now run, a task selection will show.
![BOM](https://raw.githubusercontent.com/wiki/HendriXML/KiCad-BOM-reporter/Images/ProjectListTasks.png)

For each schema component group (same specification) one or more task can be selected, which will create part items in the PartKeepr project.
![BOM](https://raw.githubusercontent.com/wiki/HendriXML/KiCad-BOM-reporter/Images/ProjectListPartKeepr.png)

There is also the possibility to remove some or all previous items from the PartKeepr project.