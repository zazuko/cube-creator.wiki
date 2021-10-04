The input data needs to be prepared in valid CSV (Comma separated values) files .

# Basic Requirements

- **UTF8 Encoding**
  
  All CSVs must be in UTF8 encoding, otherwise special characters will wrongly displayed. On Windows we recommend Notepad to detect and change encoding. (The easiest way to tell if it's UTF8 is to open the file in notepad.exe and click "Save as". Whatever encoding is proposed is the actual encoding of your CSV.)

- **Syntactic Validity**
  
  - **Quotes within a string** must be **doubled** (`"Hans ""Johnny"" Müller"`) 
  - Float, Decimal: **Decimal character** is `.`, thousands separators are not supported.
  - If the string **contains the separator** character or quotes then it must be enclosed in **quotes** (`"Hans, Heiri"`). 

  The following tool can check the syntactic validity of your CSV: https://zazuko.com/csv-validate/ (This tool works inside your browser and thus might need, depending your machine, some time for bigger CSV files.)
  
  For a more in depth description of syntactic validity please refer to [RFC4180](https://www.ietf.org/rfc/rfc4180.txt)



# Formats
It is important to make sure the values of a column are in the correct **format** .

- **Dates and Time**
  
  - `Date`: Data must be in [**xsd:date**](https://www.w3schools.com/xml/schema_dtypes_date.asp) format (example: `2001-01-31`)
  - `Time`: Data must be in [**xsd:time**](https://www.w3schools.com/xml/schema_dtypes_date.asp) format (`17:30:00`)
  - `DateTime`: Data must be in [**xsd:datetime**](https://www.w3schools.com/xml/schema_dtypes_date.asp) format (example: `2001-01-31T17:30:00`)

- **Geo Coordinates**
  In general are geo spatial data (shapes, linkes, points) solved by using concepts like municipalities or measurement stations which are provided through shared dimensions. It is only possible to provide coordinates directly with the input data, which needs to be decimal WGS84 coordinates. (E.g. 46.7937, 7.1589). If you have LV95, or LV03 coordinates need to be converted upfront. See [NAVREF](https://www.swisstopo.admin.ch/de/karten-daten-online/calculation-services/navref.html)

- **Units**
  
  Make sure that the the rows with the input data should not feature any units (e.g. °C or kg) as they are added afterwards explicitly per dimension.

# Exporting from Excel
_I propose to avoid footnotes as much as possible, and to directly write the information where it belongs (in order to avoid too much scrolling when reading)._
_If we still want footnotes, that currently do not work in this page, we might find information [here](https://stackoverflow.com/questions/25579868/how-to-add-footnotes-to-github-flavoured-markdown/25584585)._

- Excel uses your system defaults for CSV export and there is no way you could specify the separator character during export[^footnote-excel-delimiter]
  - While Cube Creator can basically handle different field delimiters the "Replace CSV" feature can't. So you might make sure you've got the right one from the beginning.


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


[^footnote-excel-delimiter]: How to change the delimiter (on Windows) is described here: https://www.koskila.net/how-to-change-the-delimiter-when-exporting-csv-from-excel/
