## Lindas
### Opendata.swiss Categories
### BAFU Specific Categories


## visualize.admin.ch
### Needed attributes that a cube shows up on visualize.admin.ch
Based on https://github.com/zazuko/rdf-cube-schema-viz/blob/master/README.md#version-history-of-cubes it is necessary to attache to the cube

1. A `schema:creativeWorkStatus` to the cube, possible choices are:
    
    ```
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/creativeWorkStatus/Draft>
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/creativeWorkStatus/Published>
    ```
2. A `schema:workExample` to the cube as follows:
    
    ```
    <cube> schema:workExample <https://ld.admin.ch/application/visualize>
    ```

## opendata.swiss
1. A `schema:creativeWorkStatus` to the cube, possible choices are:
    
    ```
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/creativeWorkStatus/Draft>
    <cube> schema:creativeWorkStatus <https://ld.admin.ch/vocabulary/creativeWorkStatus/Published>
    ```
2. A `schema:workExample` to the cube as follows:
    
    ```
    <cube> schema:workExample <https://ld.admin.ch/application/opendataswiss>
    ```
3. Per [opendata.swiss Organisation](https://register.ld.admin.ch/opendataswiss/org) a new harvester needs to added to opendata.swiss CKAN.