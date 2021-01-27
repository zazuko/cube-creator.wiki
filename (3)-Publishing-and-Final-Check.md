  * click on publish to make the cube public
    * only the last "transformation" gets published
  * check in visualize.admin.ch if cube is available

## Open questions
Fabian  
* each time the 'Start publication' button is pressed, the cube is published to a new graph with an incremental number. If I understand correctly, many versions of a cube could thus exist in the triple-store. What does it mean ? how to handle those different graphs (possibility to "replace" the last version for instance)? In the visualization tool, is it clear which one is accessed/displayed (maybe if a visualization is done on version /3, when version /4 is published then the visualization automatically takes the last one ?)
I do not know what decisions were taken here, but I guess this needs to be either addressed or well documented.
Certainly related to: https://github.com/zazuko/cube-creator/issues/330
* how to know that the current settings on the screen correspond to the values in the Designer/Publication. That is, how to know that a "transform" has been done after the last modifications. 
This could be a nice-to-have for a next version, but we could now maybe just have a time-stamp for the last modification that could be compared to the existing timestamp of the last transformation and also existing timestamp of the publication