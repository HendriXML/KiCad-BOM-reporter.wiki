# Setup - work in progress..
## Files needed

* **Interpreter** (tool to run the scripts):
  * \Interpreter\\XMLScriptInterpreter.exe
* **Main script** (needed to create a BOM report, and gives the possibility to enhance PartKeepr data):
  * \Script.Project\Generate BOM.xml
* **Generate ESerie BOM** (a script that generates a BOM file with E-Serie values):
  * \Script.Project\Generate ESerie BOM.xml
* **Batch files** (easy way to startup the above BOM file):
  * \Run ESeries.cmd
* **E-Series BOM** (a constructed BOM, with series of resistors):
  * \Resources.Project\ESeriesBOM.xml
* **Libraries** (required libraries):
  * \Script.Common.Electronics\
* **XML Schema's:** (handy when editing xml-files):
  * \XmlSchemas.Common.XmlScript\
  * \XmlSchemas.Common.CodeGen\
  * \XmlSchemas.Common.KiCadBOMReporter\
* **Schema component mappings** (needed to map symbols to componentkinds):
  * \Resources.Project.ComponentMappings\

## Database connection configuration
Install a ODBC/OleDB Provider, for my database server I needed a driver from this location:
[https://downloads.mariadb.com/Connectors/odbc/connector-odbc-3.0.6/](https://downloads.mariadb.com/Connectors/odbc/connector-odbc-3.0.6/)

And setup a ODBC link using the installed ODBC provider to your MariaDB/MySQL database, best name it: PartKeepr like this:

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC.png)

By following these steps:

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB-1-DBName.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB-2-Login.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB-3-Characterset.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB-4-options.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB-5-ssloptions.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/ODBC-MariaDB-6-settings.png)


Alternative ways of connecting are possible, only a valid connectionstring needs to be provided. The main script has a inifile section for it.


## Configuration of PartKeepr
The scripts shows in one of the report tabs what parts specifications are read. These specification can be enhanced by:

* Adding inifile sections to the description of the category
* Adding partparameters (text or nominal value)

I will show how to make categories, which can be used to test a E-Series BOM file. The end result looks like this:
![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/PartKeeprResistorsReport.png)

Some categories have a functional description, which are below:

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/PartKeeprCategoryElco.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/PartKeeprCategoryCeramic.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/PartKeeprCategoryZenerdiode.png)

![XmlScriptInterpreter](https://github.com/HendriXML/KiCad-BOM-reporter/blob/master/Wiki/SetupStepsImages/PartKeeprCategoryResistors.png)






## Startup from KiCad 5.0
KiCad expects a console application, so we start it via cmd.exe


cmd /c start "XMLScriptInterpreter" "{your path}\XMLScriptInterpreter.exe" "{your path}\Generate BOM.xml" /var BomFilename "%I" /var ProjectDirectory "%O" /Execute