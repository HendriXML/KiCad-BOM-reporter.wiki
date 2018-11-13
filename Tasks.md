# Tasks
In the inifile section of the main script there's the possibility to set a task that will be executed when running the script. With the /AltConfig parameter option it is also possible to make seperate ini-files for the configuration of different actions.
```ini
[Tasks]
;None=0, ReportStorageLocations=1, ReportPartKeeprProjects=2, CreateUnmatchedParts=3, ChangeProjectParts=4, ChangePartNames = 5, ChangePartDescriptions=6
TaskKind=6
ExportProjectID=3
ExportUnmatchedComponentsStorageID=1
```
Before running the script, one might check "Simulation mode" first. In this mode changes will only be reported, but not really changed in the database.

## ReportStorageLocations
Shows storage locations whom ID can be set to ExportUnmatchedComponentsStorageID under the [Task] section. A storage location is needed when creating new parts. It is advisable to have a storage location "New parts" just for this purpose.
Tasks that will need such an ID are: CreateUnmatchedParts, ChangeProjectParts

## ReportPartKeeprProjects
Shows projects whom ID can be set to ExportProjectID under the [Task] section. A project is needed when adding a project part.
Tasks that will need such an ID are: ChangeProjectParts

## CreateUnmatchedParts
Creates parts of the schema component listing that don't exist in PartKeepr yet. First the best category is determined. This is the category with the most matching parameters. ComponentKind matching is the only must, and it won't match a category with contradicting parameter values, eventhough "overriding" those could be possible. Then a part is created in this category, with all the missing part parameters. Values that are inherited from the category won't be "duplicated".

## ChangeProjectParts
Adds or removes part to or from the project. New parts can be created when needed, just like with the action CreateUnmatchedParts
.

## ChangePartNames
Allows you to normalize part names. Values can be formatted in various ways. Even with different prefix symbols characters, the like for micro, (u, μ and µ (looks the same but has a different character code)) are supported when reading values. In the script those are decoded and reformatted in a uniform way. With this action one can write this new value back. The task is checked by default if there are no differences.

## ChangePartDescriptions
The script is in most situations able to make a very nice new descriptions with accumulated parameter values (also those that are inherited). This can be a real time saver, just check the parts that need a new description.