# Localization
Almost every text (rare error messages excluded) used in the scripts are placed in a seperate (language dependent) file and referenced as a constant. This makes it possible to support more languages than the current 2, Dutch and English.
To change a language only one line of “code” in the main script “\Script.Project\Generate BOM.xml” import section needs to be changed.

The strings from component kind names and headers are generated from another suplied file.