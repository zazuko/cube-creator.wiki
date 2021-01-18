Documentation

* [[Context]]
  * Project Overview
  * What is a Cube?

* [[CSV Preparation]]
  * Basic Requirements
    * CSV Formal Integrity (Correct encoding, Syntax)  (utf-8 .. csvlint.io / )
      * Excel Export Details?
    * Datatypes
      * Dateformat (only ISO https://en.wikipedia.org/wiki/ISO_8601#Dates)
      * Decimal Point is a Point, thousands operators not support
      * Coordinates (need to be WGS84)
  * Missing Values
    * are in general to be avoided (identifiers are a must, cross check with danis tutorial)
    * need to be an empty field (no special string or similar allowed)
    * non symmetric (e.g. missing values starting from 2010 for only one station)
  * Multilinguality
    * if a dimension is nominal (names) the 4 languages need to be provided in the csv if necessary to show them correctly.
    * metadata can be added in all languages in the tool

* [[(1) Cube Mapping]]
  * (tutorial Dani)
  * scale of measures

  * properties? which ones to use?
    * schema:name for external
  * dimensions:
    * if a value can be translated we need a new table (identifient)
    * if no identifier is available use best the english name as identifier
  * how to add units?

(coffee break)

* [[(2) Meta Data and Manual Validation in Cube Preview]]
  * Add the metadata
    * Cube
    * Dimensions
      * scale-of-measurement
  * check the cube
    * check if cube is complete (all data was converted)
    * all languages
    * check for scale-of-measures

* [[(3) Publishing and Final Check]]
  * click on publish to make the cube public
    * only the last "transformation" gets published
  * check in visualize.admin.ch if cube is available

* [[Glossary]] (z.B. identifier)

* [[Technical Addendum]]
  * SPARQL Queries to check the cube