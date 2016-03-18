
Initially, while creating the contracts publishing block will look like this,
 ![](https://cloud.githubusercontent.com/assets/7577697/13873769/c2c44b10-ed1b-11e5-8f5c-a37645767cbc.png)
* All elements(Metadata,PDF Text and Annotations) are in the draft state.

### Metadata 
* When the process complete the workflow block looks like this .
* Only metadata is allowed to complete.

![](https://cloud.githubusercontent.com/assets/7577697/13873850/4b69e7f4-ed1c-11e5-8267-b8c80c314e09.png)

* When completing the metadata, it is allowed either to Publish or Reject.

  ![3](https://cloud.githubusercontent.com/assets/7577697/13874227/985ebdee-ed1e-11e5-9bc1-934ab9c21b89.png)

* After publishing the metadata, it look like.

 ![4](https://cloud.githubusercontent.com/assets/7577697/13874398/bbdee6b2-ed1f-11e5-9b8d-42330d276791.png)

* Last Published date is updated .
* Metadata also includes the publishing of PDF.
* Now, Metadata is allowed to unpublish and state is published.
* Similarly, after rejecting : state=> "Rejected" .

  ![5](https://cloud.githubusercontent.com/assets/7577697/13874507/768a89ee-ed20-11e5-8c00-d064310bbb5e.png)


### PDF Text 

* Choose Text Type: Acceptable .

![6](https://cloud.githubusercontent.com/assets/7577697/13875179/7823db08-ed24-11e5-88d9-5f15e94a2ea8.png)

* When the text type is "Acceptable" and Metadata is in "Published" state, then PDF Text is allowed to complete.

![7](https://cloud.githubusercontent.com/assets/7577697/13875269/f8f027d2-ed24-11e5-8f39-289e88e96f1d.png)

* After completing , it can be published or rejected . Same as Metadata.

* After publishing PDF Text , Last Published date is updated.

![8](https://cloud.githubusercontent.com/assets/7577697/13875625/1ce4928e-ed27-11e5-9566-83b5aefc2041.png)

### Annotation

* To complete Annotations, Metadata and PDF Text must be in published

![9](https://cloud.githubusercontent.com/assets/7577697/13875725/a5e2114c-ed27-11e5-81b8-db171852f003.png)

* Similarly on publishing Annotations , the Last published date for annotation is updated and  block looks like
 

![10](https://cloud.githubusercontent.com/assets/7577697/13875936/e63524c2-ed28-11e5-856b-cb803fe66fbb.png)


* When all the elements(Metadata, PDF Text and Annotation) is once published . Then "Publish All" and "Unpublish All" button is displayed.

![11](https://cloud.githubusercontent.com/assets/7577697/13876026/733a5bb2-ed29-11e5-8d80-21b27b0f4edc.png)


## Note

* If any one of the above element is edited , it goes in the Draft state.
* If the Text type is "Needs Editing" or "Needs Full Transcription", PDF Text cannot be published.