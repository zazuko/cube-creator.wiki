# Tutorial


# Concepts
## Mapping as Literal Property vs. Mapping as Dimension

Please be aware of thew fact that by default columns are mapped as (non-dimensional) literal attributes. If you want to treat a column as a dimension you will need to create a (non-observation-) table from that column and link to it using the "Link to another table" feature. A discussion on how to maybe simplify this process is here: https://github.com/zazuko/cube-creator/issues/441

# 1. CSV Mapping

## Data Types

| Data type | Format | Example |
| ------ | ------ | ------ |
| boolean | "true" or "false" ("0" and "1" aren't supported by jan-2021) | true |
| date | YYYY-MM-DD | 1879-04-19 |
| dateTime | YYYY-MM-DDThh:mm:ss | 1972-06-25T22:30:00 |

# 2. Cube Designer

## scale of measures
## properties? which ones to use?
  * schema:name for external  
Fabian: We certainly have to clarify which very common property to use for labels, descriptions, identifiers, etc.  To avoid having a mix of rdfs:label vs schema.name for instance in different datasets.  
Because some very standard vocabularies define the same kind or properties (rdfs, schema.org, dublin core)

## dimensions:
  * if a value can be translated we need a new table (identifient)
  * if no identifier is available use best the english name as identifier
  * Dimensions are always displayed as one column using their schema:name for display. So if additional fields are supposed to be available in visualize they will need to be mapped into a separate dimension.

## how to add units?

## Open questions
Fabian  
* When only one string value is available, and it should be used for the 4 languages, do we have to define 4 fields with the same column and a different language tag, or can we simply add one field with no language tag ? (depending on how this is handled by the Visualization tool)