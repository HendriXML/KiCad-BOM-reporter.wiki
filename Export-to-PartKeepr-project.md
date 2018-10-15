# Export to PartKeepr project
In the config section of the tool it is possible to set a ExportProjectID value to the id of an existing project.
To find such an id, it is possible to set this key to a ? first like:
```
[Settings]
ExportProjectID=?

```
When the script is now run (don't reload, that will also reload the config values) the PartKeepr projects with corresponding id's will be reported. 
![BOM](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/Images/ProjectsPartKeepr.png)
Set the right id in the following way:

```
[Settings]
ExportProjectID=2
```

When the script is now run, a task selection will show.
![BOM](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/Images/ProjectListTasks.png)

For each schema component group (same specification) one or more task can be selected, which will create part items in the PartKeepr project.
![BOM](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/Images/ProjectListPartKeepr.png)

There is also the possibility to remove some or all previous items from the PartKeepr project.