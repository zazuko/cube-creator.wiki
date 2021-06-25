# Cube Creator Context

# Why should you create Cubes?

A good amount of data in organisations is maintained in tables with multiple columns. Typically you can think of a multitude of Excel or CSV tables. This data often has a dimension which describes the time, sometimes other dimensions for classifying the data, and in most cases some actual observed values or counts.

Such tables are holding the data in a structured form, but most of the time, the information to understand the columns and also the necessary metadata enabling the creation of use-full representations in charts and visualisations is missing.

With the creation of Cubes you as data provider and domain specialist of the data are able to augment and annotate your data with everything necessary to understand the input data – directly in the to be published dataset. Finally can fully annotated Cubes also be used to visualize your data with tools like https://visualize.admin.ch .

# How can we create Cubes?

The [Cube Creator](https://cube-creator.lindas.admin.ch/) allows us to transform data provided as [clean CSV](CSV-Preparation) into a standardised [RDF Cube](https://cube.link) format. In a second step in the Cube Creator, the Cube Designer you can annotate the Cube with the necessary descriptive and technical metadata. Further is it possible to map common values to known concepts (e.g. Cantons, Municipalities, Companies, Departement) which further augments the data at hand. Finally the Cube Creator allows to manage the publishing of the Cube on [LINDAS](https://lindas.admin.ch) which allows it to be consumed through https://visualize.admin.ch (for end-users) and queried on https://lindas.admin.ch/sparql/ (for developers).


# What do you need create a Cubes?

Another way of thinking about Cubes are multi-dimensional representations of your input tables.

`image cube`

In the image above we have a cube with 3 dimensions.

What is missing 


Fabian: I am no cube specialist, and no statistics specialist either, so I would need some help here, but I start with some questions/discussions that seems needed IMHO.
The goal would certainly be to describe a Cube as simply as possible, so that "Excel" users will understand the tool, and Statistical experts, who are familiar with complex cubes, would also understand the tool.

I did not find a specific description of what a cube is on [Zazuko's cube page](https://github.com/zazuko/rdf-cube-schema), and the definition given for the [W3C Data Cube](https://www.w3.org/TR/vocab-data-cube/#cubes-model) seems too complex.  

Would it be possible to simplify the description, for instance:  
"A cube is a collection of observations.  
Within this tool, a cube can be seen as a table or matrix (similar to a spreadsheet), where each line is an observation and each column is a dimension.
All observations of a cube have the same structure (i.e. same dimensions)"  

That proposal would reduce the concept of "Cube" (a multi-dimensional representation) to the concept of Table (a two-dimensional representation)   
-> would that be ok ? maybe yes, as the main definition of the cube is the "Observation **table**".  
And maybe here we should take into consideration the further coming explanation about "literal" vs "link to another table" situation.  
This representation of a main table with links to "secondary" tables should be clear for the end-users, as already discussed with Véronique (similar to databases, spreadsheet, etc.).

This vision can make sens if, compared to the W3C RDF data cube that makes distinctions between 3 different components "dimensions, attributes and measures", Zazuko designed its cube with a much "simpler" concept where those 3 components are now just "dimensions", is it the case ?

My current understanding is that "column" refers to the columns of the CSV files, and "dimension" can be used for each line of an Output table (for both, literal value and link to another table). This understanding does match the wording on the Cube Designer, where each icon is labeled "edit dimension metadata" (for both, literal value and link to another table), and it also matches the current [page for the Cube Designer](https://github.com/zazuko/cube-creator/wiki/2.-Cube-Designer).

The [Mapping as Literal Property vs. Mapping as Dimension](https://github.com/zazuko/cube-creator/wiki/1.-CSV-Mapping#mapping-as-literal-property-vs-mapping-as-dimension) makes a distinction between "literal" vs "dimension", which is also not clear to me (and to Veronique neither, see her comment there), all those terms need clarification now.

Was any decision taken about this, is there still a need to go further with the issue [Implement naming concept / consistent wording](https://gitlab.ldbar.ch/bafu/umweltdatenkiosk-planning/-/issues/162)

Question: do we reuse the former [glossary](https://gitlab.ldbar.ch/bafu/umweltdatenkiosk-planning/-/wikis/Glossary) ? if yes, it will need clean-up and clarification (still mentions of "pipeline", "rdf", etc.)