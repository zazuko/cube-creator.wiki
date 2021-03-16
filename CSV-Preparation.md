# Tutorial
Check validity of your CSV with: https://zazuko.com/csv-validate/

# Basic Requirements

- All CSVs must be in **UTF8 encoding** (otherwise special characters woll look weird). We recommend Notepad on Windows to detect and change encoding[^footnote-utf8].
- Make sure the values of a column are in the correct **format** (or use Data Type `string` which is also the default)  
_Fabian: I would suppress here this "(or use Data Type `string` which is also the default)", as there is no data type set inside the .csv. And I did add some mentions about this on the [CSV Mapping](https://github.com/zazuko/cube-creator/wiki/1.-CSV-Mapping#data-types) page under "data types", where things still need to be clarified._  
  - `Date`: Data must be in **xs:date** format (example: `2001-01-31`)
  - `DateTime`: Data must be in **xs:datetime** format (example: `2001-01-31T17:30:00`)
  - `String`: If the string **contains the separator** character or quotes then it must be enclosed in **quotes** (`"Hans, Heiri"`). **Quotes within a string** must be **doubled** (`"Hans ""Johnny"" Müller"`) 
  - Float, Decimal: **Decimal character** is `.`, thousands separators are not supported.
- CSV formal integrity can be checked by https://zazuko.com/csv-validate/ (which has quite some problems with different separator characters though)
    * tbd
      * Excel Export Details? _Seems done here under_
      * Coordinates (need to be WGS84)

# Exporting from Excel
_I propose to avoid footnotes as much as possible, and to directly write the information where it belongs (in order to avoid too much scrolling when reading)._
_If we still want footnotes, that currently do not work in this page, we might find information [here](https://stackoverflow.com/questions/25579868/how-to-add-footnotes-to-github-flavoured-markdown/25584585)._

- Excel uses your system defaults for CSV export and there is no way you could specify the separator character during export[^footnote-excel-delimiter]
  - While Cube Creator can basically handle different field delimiters the "Replace CSV" feature can't. So you might make sure you've got the right one from the beginning.
- Make sure your dates and times are formatted correctly as the column format fill be used for export
  - Date format is **yyyy-mm-dd**
  - Time format is **hh:mm:dd** ()
  - DateTime format is **yyyy-mm-ddThh:mm:ss**[^footnote-excel-mm]

# Missing Values
    * are in general to be avoided (identifiers are a must, cross check with danis tutorial)
    * need to be an empty field (no special string or similar allowed)
    * non symmetric (e.g. missing values starting from 2010 for only one station)

Fabian: is this [remark](https://gitlab.ldbar.ch/bafu/umweltdatenkiosk-planning/-/issues/171) relevant or not:  
"Default value: how to differentiate a value which is "non available" from a 0 or "" default value ? And how to take this into account when visualizing data, making aggregates (ignore a default value instead of counting it), etc. This is not my domain of expertize about statistics, just rising up the question"

# Multilinguality
    * if a dimension is nominal (names) the 4 languages need to be provided in the csv if necessary to show them correctly, one language in one column.
    * metadata can be added in all languages in the tool


[Excel-Anleitung_Umwandlung_einer_Kreuztabelle_in_eine_flache_Tabelle.docx](uploads/0813b76e6326a35e5c59871ac7ed1cd1/Excel-Anleitung_Umwandlung_einer_Kreuztabelle_in_eine_flache_Tabelle.docx)

# Replacing a CSV with a new one

Any CSV can be replaced by a new one, if the following conditions are met

- Separator Character remains the same
- All columns from the old CSV are still present (case sensitive)

In other words, the following changes are allowed

- Additional columns
- Different order of columns
- Different row content

@Fabian : the function to replace, download, edit, delete a csv is not very visible to the user. I mean the symbol with the three dots ... Could mention here or in the right place where this function is located.

## Open questions
Fabian  
* What are the constraints about columns names (first line of the .csv): space allowed (posed problems in former versions, seems ok with 0.1.18) ? accents allowed (French "é" /german "ö") ? 
* Clarify the maximum .csv size, on each environment (int/prod), should be 256 MB now.  And describe the way to handle larger files (Michael talked about that).  

Veronique : 
* you should mention that if format requirements are not met, the CSV will still be imported . However, the data type cannot be specified correctly during the mapping. Could you explain the consequences if the data type can't be specified.  Consequences on the use of the data by Visualize?  
* Boolean data format must be true/false?
* Missing values : are to be avoid but...it's very common to have missing values in our data. It is therefore important to explain here what happens at the cube level and/or in Visualize in the case of missing values. Should we use the "Default value" field (available under "Edit column mapping") in case of missing values? If yes, please explain how.
* non symmetric (e.g. missing values starting from 2010 for only one station) : Could you explain how to deal with this case.

# Footnotes

[^footnote-utf8]: The easiest way to tell if it's UTF8 is to open the file in notepad.exe and click "Save as". Whatever encoding is proposed is the actual encoding of your CSV.
[^footnote-excel-delimiter]: How to change the delimiter (on Windows) is described here: https://www.koskila.net/how-to-change-the-delimiter-when-exporting-csv-from-excel/
[^footnote-excel-mm]: Don't ask how Excel tells the difference between "mm" and "mm"
