# Adding the Metadata
  * Cube
  * Dimensions
    * scale-of-measurement  
Fabian: column metadata: what should be/should there be a scale of measure for a link to another table ? -> certainly related to what that other table means ?  
Maybe explain here the use of that scale-of-measure ?  

# Check on correctness of the Cube
  * check if cube is complete (all data was converted)
  * all languages
  * check for scale-of-measures

# Languages
Metadata fields should in most cases be provided with multiple languages. Every language is added as a new string and the language tag added in the back.
It is technically possible to provide two different texts with the same language, but it is not recommended as the end-user application might randomly decide which one to use.