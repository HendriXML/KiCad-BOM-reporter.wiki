# Setup
## Files needed

Interpreter
\Interpreter\XMLScriptInterpreter.exe

Main script is:
\Script.Project\Generate BOM.xml

Libraries:
\Script.Common.Electronics\

XML Schema's:
\XmlSchemas.Common.XmlScript\






## Startup from KiCad 5.0
cmd /c start "XMLScriptInterpreter" "{your path}\XMLScriptInterpreter.exe" "{your path}\Generate BOM.xml" /var BomFilename "%I" /var ProjectDirectory "%O" /Execute