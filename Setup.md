# Setup
## Files needed

**Interpreter:**
\Interpreter\XMLScriptInterpreter.exe

**Main script is:**
\Script.Project\Generate BOM.xml

**Libraries:**
\Script.Common.Electronics\

**XML Schema's:**
\XmlSchemas.Common.XmlScript\

## Database connection
Install a ODBC/OleDB Provider, for my database server I needed a driver from this location:
[https://downloads.mariadb.com/Connectors/odbc/connector-odbc-3.0.6/](https://downloads.mariadb.com/Connectors/odbc/connector-odbc-3.0.6/)

Setup a ODBC link using the installed ODBC provider to your MariaDB/MySQL database, best name it: PartKeepr

Alternative ways of connecting are possible, only a valid connectionstring needs to be provided. The main script has a inifile section for it.


## Configuration of PartKeepr
The scripts shows in one of the report tabs what parts specifications are read. These specification can be enhanced by:

* Adding inifile sections to the description of the category
* Adding partparameters (text or nominal value)

## Startup from KiCad 5.0
KiCad expects a console application, so we start it via cmd.exe


cmd /c start "XMLScriptInterpreter" "{your path}\XMLScriptInterpreter.exe" "{your path}\Generate BOM.xml" /var BomFilename "%I" /var ProjectDirectory "%O" /Execute