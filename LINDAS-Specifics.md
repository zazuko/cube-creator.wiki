## Lindas

### Predicates use for Sorting
Current usage of predicates on the observations used to propose sorting on in visualize.admin.ch:

* schema:name -> Name / Nom / Name
* schema:identifier -> Identifikation / identifient / Identifier
* schema:alternateName -> Abkürzung / abréviation / Abbreviation

To specify the order of values in a dimension one can use schema:order. For example to specify which value in an ordinal scale is lower than another. Example in [Cube-Creator](https://int.cube-creator.lindas.admin.ch/app/cube-projects/cube-project!!28-finanzielle-situation-der-schweizer-online-medienangebote-kbwzndeywpl/csv-mapping) (EIAM access required) and on [LINDAS](https://s.zazuko.com/3detWe1)

### Opendata.swiss Categories
The categories defined by [opendata.swiss](https://opendata.swiss/de/group/) are reflected and used through https://register.ld.admin.ch/opendataswiss/category

### BAFU Specific Categories
BAFU Specific Categories are based on https://register.ld.admin.ch/foen/theme 

## visualize.admin.ch

### Specifics for GeoShapes in Lindas / geo.ld.admin.ch
Dimensions with a `meta:dataKind` attached [`schema:GeoShape`](https://zazuko.github.io/rdf-cube-schema/#meta-datakind-temporal-spatial) need a [`geo:hasGeometry`](http://www.opengis.net/ont/geosparql#hasGeometry) per entry attached (e.g. https://ld.admin.ch/dimension/bgdi/biota/productionregions/4), pointing to the corresponding entry (e.g. https://geo.ld.admin.ch/biota/productionregion/geometry/4) on the [Swisstopo Endpoint](https://geo.ld.admin.ch/) reachable per SPARQL on https://geo.ld.admin.ch/query. 

### Needed attributes that a cube shows up on visualize.admin.ch
Based on https://github.com/zazuko/rdf-cube-schema-viz/blob/master/README.md#version-history-of-cubes it is necessary to attache to the cube

1. A `schema:creativeWorkStatus` to the cube, possible choices are:
    
    ```
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/CreativeWorkStatus/Draft>
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/CreativeWorkStatus/Published>
    ```
2. A `schema:workExample` to the cube as follows:
    
    ```
    <cube> schema:workExample <https://ld.admin.ch/application/visualize>
    ```

3. A `schema:hasPart` , and type `schema:CreativeWork` to the cube parent:
    
   ```
   <parent> a schema:CreativeWork.
   <parent> schema:hasPart <cube>.
   ```

## Needed attributes that a cube shows up on opendata.swiss
1. A `schema:creativeWorkStatus` to the cube:
    
    ```
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/CreativeWorkStatus/Published>
    ```
2. A `schema:workExample` to the cube as follows:
    
    ```
    <cube> schema:workExample <https://ld.admin.ch/application/opendataswiss>
    ```
3. Per [opendata.swiss Organisation](https://register.ld.admin.ch/opendataswiss/org) a new harvester needs to added to opendata.swiss CKAN.

## Expiration of old cubes by newer ones

Upon publication of a new version of a cube the legacy versions feature an additional property to inform the above Tools of its expiration.

```
<cube> schema:expires ?dateTimeOfUpdate
```
To filter for the *latest published version of a cube* a SPARQL query typically includes

```
<parent> schema:hasPart ?cube .
?cube a cube:Cube .
?cube schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/CreativeWorkStatus/Published> .
FILTER( NOT EXISTS { ?cube schema:expires ?ex . } )
```

## Publishing profile for new organizations

An organization may request its publishing profile for cube creator by opening an [issue](https://github.com/zazuko/cube-creator/issues) and providing the following information:

- _A short identifier_. The identifier should be the English abbreviation of the organization. It will be used in namespaces hence the [guidelines](https://lindas.admin.ch/governance/URI-templates/) allow only lowercase letters.

- _A label in multiple languages_. The required languages are English, German, French and Italian.

- _The subject_. One of the [theme-based subdomains](https://lindas.admin.ch/governance/namespaces/#content-theme-based-subdomains) of `ld.admin.ch`.

- _The organization IRI_. It will be used as the default value in cubes for the property `cube:observedBy`. It may be an [office](https://ld.admin.ch/office) or some other organization above or below in the hierarchy.

As an example, the following is the data for the Federal Administration Training Centre:

- _identifier:_ fatc
- _label en:_ Federal Administration Training Centre
- _label de:_ Ausbildungszentrum der Bundesverwaltung
- _label fr:_ Centre de formation de l'administration fédérale
- _label it:_ Centro di formazione dell'Amministrazione federale
- _subject:_ education.ld.admin.ch
- _IRI:_ https://ld.admin.ch/office/V.1.4


A separate registration process is needed to publish cubes also on [opendata.swiss](https://handbook.opendata.swiss/de/index.html).
