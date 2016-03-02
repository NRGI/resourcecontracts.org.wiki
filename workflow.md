# Workflow of publishing contract

Initially, while creating the contracts publishing block will look like this,
 ![](https://cloud.githubusercontent.com/assets/7577697/13457540/dc2da638-e090-11e5-8f84-e0308ed43b74.png)
  
  * All the elements(Metadata,PDF Text and Annotations) are in draft state.
  * Only the metadata is allowed to publish.

 
After selecting the Text Type : Acceptable and publishing the metadata, publishing block will look like this,

 ![](https://cloud.githubusercontent.com/assets/7577697/13458382/11c4c886-e095-11e5-856b-204fd3f6f061.png)

* Metadata last published date is updated .
* PDF Text is allowed to hide/unhide in subsite with Show PDF Text toggle button .
* To publish the PDF Text, Metadata must be in published state , Text Type must be acceptable and Show PDF Text must be true.
* Similarly, for publishing the Annotations, Metadata and Annotations must be in published state. 
* Now the PDF Text is allowed to Complete -> Publish or Reject .

 ![](https://cloud.githubusercontent.com/assets/7577697/13458602/49a1b1d2-e096-11e5-832d-68a9807e88e3.png)

* When the Metadata and PDF Text is published, Publish All and Unpublish All buttons are displayed.
* PDF Text published date is updated.


## Note

* If any one of above element is edited , it goes in Draft state.
* If the Text type is "Needs Editing" or "Needs Full Transcription", PDF Text cannot be published.