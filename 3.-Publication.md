## Publication Process

Finally once your cube is ready inside the Cube Creator, the last step is to publish the work to the public database, where it will be picked up by the various applications. Only the last transformed (shown in Cube Designer Step) will be published. Please make sure to have transformed the latest CSV uploaded before publishing.

* Click on publish to publish the cube to the public database.
  * Only the last "transformation" gets published, and it is published in the chosen Status of the cube metadata. (See below.)
* If the cube is marked as "Publish to" visualize.admin.ch you can check in visualize.admin.ch if the cube is available.
* Currently every time a cube gets published, a new full version is pushed to the public database. The old versions still stay available to assure applications using the old versions can stay alive. But only the latest Version is published in the endpoint.

> :warning: **It is not possible to un-publish any data from the public database.**
>
> Make sure that the published data is of non-sensitive nature.


## Different Publication States (Published / Draft)
The behaviour of different publishing orders:

* **Draft only**
  
  The Draft is shown in the consuming applications in draft status.

* **Published after Draft**
  
  The published version super seeds the draft version, the draft version is not shown anymore. (But still accessible.)

* **Draft after Published**
  
  The published version stays the main version, the new draft version is shown in draft status.
