## Lindas

### Predicates use for Sorting
Current usage of predicates on the observations used to propose sorting on in visualize.admin.ch:

* schema:name -> Name / Nom / Name
* schema:identifier -> Identifikation / identifient / Identifier
* schema:alternateName -> Abkürzung / abréviation / Abbreviation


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
