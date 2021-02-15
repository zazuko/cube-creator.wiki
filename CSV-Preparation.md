# Tutorial


# Basic Requirements
    * CSV Formal Integrity (Correct encoding, Syntax)  (utf-8 .. csvlint.io / )
      * Excel Export Details?
    * Datatypes
      * Dateformat (only ISO https://en.wikipedia.org/wiki/ISO_8601#Dates)
      * Decimal Point is a Point, thousands operators not support
      * Coordinates (need to be WGS84)

# Transformation of Encoding (to Unicode/UTF-8)

# Missing Values
    * are in general to be avoided (identifiers are a must, cross check with danis tutorial)
    * need to be an empty field (no special string or similar allowed)
    * non symmetric (e.g. missing values starting from 2010 for only one station)

# Multilinguality
    * if a dimension is nominal (names) the 4 languages need to be provided in the csv if necessary to show them correctly.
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
* What are the constraints about columns names (first line of the .csv): space allowed (it seems not - there were problems when creating links between tables) ? accents allowed (French "é" /german "ö") ? 
