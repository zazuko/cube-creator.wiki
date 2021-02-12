## Knowledge Graph

Status: **Draft**
	
So far the following examples have been mad

- https://environment.ld.admin.ch/foen/bil-p-01/[version]/ (Pierre, Agroscope BIL-P 01)
- https://environment.ld.admin.ch/foen/bfs-abstimmungsvorlagen-01/[version]/ (Pierre, BFS-Abstimmungsvorlagen-01)
-  https://environment.ld.admin.ch/foen/UDB0028/[version]/ (Dani, case study)
-  https://environment.ld.admin.ch/foen/udb0066/[version]/ (Dani, case study)
-  https://environment.ld.admin.ch/foen/red_lists/[version]/ (Fabian Red List Test 1)
  - Observation Table: Identifier template `{Year_Issue}/{GROUP_ID}/{Status_CODE}`
  - Dimension "Status": Identifier template `Status/{CODE_ID}`
  - Dimension "ArtenGruppe ": Identifier template `ArtenGruppe/{GROUP_ID}`
  - Dimension "Taxonomy_Taxon": Identifier template `Taxon/{Group_Taxon}`
  - Dimension "Taxonomy_Class": Identifier template `Taxonomy_Class/{Class}`
  - Dimension "Taxonomy_Phylum": Identifier template `Taxonomy_Phylum/{Phylum}`
  - Dimension "Taxonomy_Kingdom": Identifier template `Taxonomy_Kingdom/{Kingdom}`


https://environment.ld.admin.ch/foen/UDB0037/1/
	
2	
https://environment.ld.admin.ch/foen/ubd28-annualmean/6/
	
3	
https://environment.ld.admin.ch/foen/red_lists/8/
	
4	
https://environment.ld.admin.ch/foen/ubd28-annualmean/7/
	
5	

	
6	
https://environment.ld.admin.ch/foen/udb28-annualmean-2/1/
	
7	
https://environment.ld.admin.ch/foen/bil-p-01/2/
	
8	
https://environment.ld.admin.ch/foen/case-study-all-data-types/2/
	
9	
https://environment.ld.admin.ch/foen/case-study-scale-of-measure/1/
	
10	
https://environment.ld.admin.ch/foen/case-study-error-handling-dimension-match/1/
	
11	
https://environment.ld.admin.ch/foen/case-study-blanks/1/

## Naming Conventions

Status: **Draft**

- Target Property (CSV Mapper)
  - All minor case
  - Use english terms if possible
- Cube Designer
  - ???

## Well Known Attributes

Status: **Draft**

We try to use the following attributes as often as possible as **target property** (CSV Mapper)

- **schema:identifier** for unique identifier columns
- **schema:name** (with optional language tag for default display of a table/dimension)
  - Alternative approach: rdfs:label

Other approaches that have been used in the pilot phase
 
- skos:broader (Fabien Red Lists for semantic relations in taxonomy)