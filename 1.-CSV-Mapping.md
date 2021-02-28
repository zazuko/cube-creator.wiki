# Tutorial


# Concepts
## Mapping as Literal Property vs. Mapping as Dimension

Please be aware of thew fact that by default columns are mapped as (non-dimensional) literal attributes. If you want to treat a column as a dimension you will need to create a (non-observation-) table from that column and link to it using the "Link to another table" feature. A discussion on how to maybe simplify this process is here: https://github.com/zazuko/cube-creator/issues/441

# 1. CSV Mapping

## Data Types

| Data type | Format | Example |
| ------ | ------ | ------ |
| [boolean](http://books.xmlschemata.org/relaxng/ch19-77025.html) | "true" or "false" ("0" and "1" aren't supported by jan-2021) | `true`, `false` |
| [date](http://books.xmlschemata.org/relaxng/ch19-77041.html) | YYYY-MM-DD | `1879-04-19` |
| [dateTime](http://books.xmlschemata.org/relaxng/ch19-77049.html) | YYYY-MM-DD**T**hh:mm:ss | `1972-06-25T22:30:00` |
| [decimal](http://books.xmlschemata.org/relaxng/ch19-77057.html) | Decimal separator is `.`, thousands separators are not allowed | `123.456`, `+1234.456`, `-.456` |
| [float](http://books.xmlschemata.org/relaxng/ch19-77095.html) | Decimal separator is `.`, thousands separators are not allowed | `123.456`, `+1234.456`, `-1.2344e56`, `-.45E-6`, `INF`, `-INF` and `NaN` |
| [int](http://books.xmlschemata.org/relaxng/ch19-77175.html) | thousands separators are not allowed | `-2147483648`, `0`, `-0000000000000000000005` or `2147483647` |
| [string](http://books.xmlschemata.org/relaxng/ch19-77303.html) | separator char must be in `"`, `"` inside quoted strings must be `""` | `Müller`, `"Müller, Hans"`, `"Hans ""Johnny"" Müller"` |
| [time](http://books.xmlschemata.org/relaxng/ch19-77311.html) | hh:mm:ss | `21:32:52`, `21:32:52+02:00`, `19:32:52Z`, `19:32:52+00:00` and `21:32:52.12679` |



# 2. Cube Designer

## scale of measures
## properties? which ones to use?
  * schema:name for external  
Fabian: We certainly have to clarify which very common property to use for labels, descriptions, identifiers, etc.  To avoid having a mix of rdfs:label vs schema.name for instance in different datasets.  Because some very standard vocabularies define the same kind or properties (rdfs, schema.org, dublin core).

Michael: For the nominal concepts in the Cube (e.g. Schadstoffe) It needs to be schema:name. As this is what the cube expects for the "label".



## dimensions:
  * if a value can be translated we need a new table (identifient)
  * if no identifier is available use best the english name as identifier
  * Dimensions are always displayed as one column using their schema:name for display. So if additional fields are supposed to be available in visualize they will need to be mapped into a separate dimension.

## how to add units?

## Open questions
Fabian  
* When only one string value is available, and it should be used for the 4 languages, do we have to define 4 fields with the same column and a different language tag, or can we simply add one field with no language tag ? (depending on how this is handled by the Visualization tool)