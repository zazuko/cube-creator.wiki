# Tutorial


# Concepts
## Mapping as Literal Property vs. Mapping as Dimension

Please be aware of thew fact that by default columns are mapped as (non-dimensional) literal attributes. If you want to treat a column as a dimension you will need to create a (non-observation-) table from that column and link to it using the "Link to another table" feature. A discussion on how to maybe simplify this process is here: https://github.com/zazuko/cube-creator/issues/441

## scale of measures
## properties? which ones to use?
  * schema:name for external
## dimensions:
  * if a value can be translated we need a new table (identifient)
  * if no identifier is available use best the english name as identifier
## how to add units?