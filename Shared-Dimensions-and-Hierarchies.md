## Shared Dimensions

Similar to the [concept tables](https://github.com/zazuko/cube-creator/wiki/1.-CSV-Mapping#concept-table) Shared Dimensions are already existing concepts which can be used to describe data cubes (i.e. [Cantons](https://ld.admin.ch/dimension/canton))

### Creating a Shared Dimension
Under the tab `Shared Dimensions` a new one can be created. There are currently two ways of starting a new Shared Dimension via Cube Creator: 
1. Define the Shared Dimension manually from scratch
2. Import a `.trig File` from a exported dimension

![Create Shared Dimension 1](https://github.com/zazuko/cube-creator/assets/111350367/dc0b50b5-b792-4f15-abd3-c7706f667903)

**Dimension name:** The Shared Dimension needs a name which should be specific to the concept it represents
**Dimension identifier:** You need provide a unique name for the Shared Dimension, which will internally used as identifier and used inside the published data.

### Adding or Changing Dimension Metadata
By pressing the :pen: icon next to the dimension title the metadata of the Shared Dimension can be accessed. The fields have descriptions to give you hints on the content. Mind that you can also open other Shared Dimensions to compare if you are unsure about the usage of the fields.

**Valid from / to:**
Under the tab `Dimension` you can find these two options which let you define a time frame of validity for the Shared Dimension. Especially the `valid to` option is crucial for marking now invalid Shared Dimensinos as *deprecated*

**Term Properties:**
Under the tab `Term Properties` you can define one or more predicates which will be used in relation to the objects in your Shared Dimension.
*Name:* Will be displayed when choosing relations in the Shared Dimension.
*Required:* Check this if the predicate is required for each of the entries in the Shared Dimension
*Allow Multiple:* Check this if this predicate can be used multiple time for the same entry
*Value type*: There are three different value types
*1.* Literal: Relationship is a specific data type (i.e. 'integer')
*2.* Shared Term: Relationship is to another Shared Dimension or within itself
*3.* Lang String: Relationship is based on a language

![Create Shared Dimension 2](https://github.com/zazuko/cube-creator/assets/111350367/961e0afc-e547-4805-b118-bea43c949c06)

### Adding Terms to a Dimension

By pressing the `+ Add term` button, the menu will open. Each new term needs a *Name* which will be displayed in the given languages and an *Identifier* * that will be added to the URI and need to be unique for each new term. On the contrary the *Identifiers* are the indices used in a dataset for the term (i.e. the identifier '1' is commonly used for the canton Zurich).
![Shared Dimensions Add Term](https://github.com/zazuko/cube-creator/assets/111350367/b29af207-6081-41b0-907f-3a10f5077571)

Under the tab `Dynamic Properties` the relationship of the term via the previously defined predicates can be determined. If there are multiple predicates via term properties defined they will all show up in this menu.

### Create Connected Shared Dimensions

Shared dimensions can use terms defined in other Shared Dimensions and combine them with their own relationships.
To do this in the menu `Term properties` the corresponting relationships with each of the shared dimensions need to be defined (i.e. in this [example](https://int.cube-creator.lindas.admin.ch/app/shared-dimensions/dimension!!noga_employees_forest_01/edit) there are two properties. One within itself and the other to another Shared Dimension). 
Defining and adding the [Dynamic Properties](https://github.com/zazuko/cube-creator/wiki/Shared-Dimensions-and-Hierarchies#adding-terms-to-a-dimension) works just as describe above.

## Hierarchies
A Hierarchy is actually a `description` or `template` of a hierarchy that is based on existing links between terms of a same Shared Dimension or from one Shared Dimension to another (linking cantons to municipalities for example).

The published hierarchies are then at disposal for the cubes edition: when [linking a dimension to a shared dimension](../wiki/3.-Cube-Designer#linking-to-shared-dimensions) in the Cube Designer, the hierarchy can also be added, and this will be a copy of an existing hierarchy description/template. This is a mandatory step if tools like Visualize must be aware of the hierarchy existing in a Shared Dimension.

### Creating a Hierarchy

To start a new Hierarchy press the `+ Create hierarchy` button and the menu will open.  
![image](https://github.com/user-attachments/assets/80cdbbae-9472-4680-98c8-a070ff870eab)  

The top of the window allows to define:  
*Name*: Will define the name of the hierarchy and will be displayed in the list of hierarchies  
*Root dimension*: From which Shared Dimension a hierarchy will be formed  
*Root*: Which term in the chosen Shared Dimension is the starting point / top of the hierarchy. A hierarchy typically starts from an "All" root node, but if the hierarchy does not have a single root node, but many, they can be added one by one.  

Then the levels of the hierarchy must be defined:  
![image](https://github.com/user-attachments/assets/a8269808-4bc0-440d-a52c-0785cbda930e)

You have to define each level of the hierarchy, to the depths of the deeper "leaf" of that tree.  
*Type*: This is an optional value, to choose a specific Class for the terms of that level.  
*Property*: This is the important and mandatory value, by choosing in the drop down the predicate that link the terms in the the Shared Dimension. This must be set according to the existing property that links the terms, and its direction.  
The existing links are typically described with `skos:broader/skos:narrower`, or for locations [schema:containsPlace](https://schema.org/containsPlace)/[containedInPlace](https://schema.org/containedInPlace).  
As a hierarchy is defined from the parent to the children, check the `Inverse` box if the Shared Dimenson defines the links from the children to the parents. Typically, `skos:narrower` and `schema:containsPlace` are from parent to children (do not check `Inverse`), `skos:broader` and `schema:containedInPlace` are from children to parent and need the `Inverse` check.

Here is an example of an existing hierarchy, with the root node "All organisms":  

![image](https://github.com/user-attachments/assets/bb3e1f25-9581-4511-8474-a6a3d9ce1641)
