
After creating a contract, publishing block will look like the image below:
 ![1](https://cloud.githubusercontent.com/assets/7577697/17805953/ba737dc6-6621-11e6-95fc-88625259ac03.png)

While text extraction process from the contract(which is in PDF format)is not complete, the publishing block will change to:

![2](https://cloud.githubusercontent.com/assets/7577697/17805955/bae18ab4-6621-11e6-9274-cc48ca2e19aa.png)

* Notice that all of the three elements -- Metadata,PDF Text and Annotations -- will be in draft states.

### Metadata 
* After the extraction process is complete, a 'Complete' button will appear in 'Action' column of Metadata. Unless you complete the action by clicking the button, you can not publish metadata and other two elements as well. 

![3](https://cloud.githubusercontent.com/assets/7577697/17805956/bb4e9852-6621-11e6-885c-0a571fdd052b.png)

* After the completion of metadata, either it can either be Published or Rejected using the buttons present.

![4](https://cloud.githubusercontent.com/assets/7577697/17806085/35382ec6-6622-11e6-8b62-c8d6bae5f862.png)

* After publishing the metadata, the block looks as shown below:

![5](https://cloud.githubusercontent.com/assets/7577697/17805958/bb807db8-6621-11e6-9955-5602cd3e3511.png)


* Published date and publisher is updated .
* Link is added to published info , which checks the availability of specific element in subsite (resourcecontracts.org or openlandcontracts.org).
* Metadata also includes the publishing of PDF.
* Now, Metadata is allowed to unpublish and state is published.
* On unpublishing metadata.
    * Metadata is deleted from elasticsearch.
    * If the state is "published" then it goes one step backward to "completed" else the state is same as earlier.
    
![6](https://cloud.githubusercontent.com/assets/7577697/17805959/bb80dcf4-6621-11e6-8089-55f99b3679f1.png)

* Similarly, after rejecting : state => "Rejected" .

![7](https://cloud.githubusercontent.com/assets/7577697/17805961/bb990824-6621-11e6-93f6-fefd126c1248.png)

### PDF Text 

* Choose Text Type: Acceptable .

![8](https://cloud.githubusercontent.com/assets/7577697/17805960/bb8e37e6-6621-11e6-8ba6-ec6843baaae2.png)

* When the text type is "Acceptable" and Metadata is in "Published" state, then PDF Text is allowed to complete.

![9](https://cloud.githubusercontent.com/assets/7577697/17805962/bbbad256-6621-11e6-8330-5677d17a468b.png)

* After completion of PDF Text, it can be published or rejected . The steps to complete,publish or reject are  same as metadata.
![10](https://cloud.githubusercontent.com/assets/7577697/17805963/bbe7245a-6621-11e6-9b82-58cc6f9228dd.png)
* After publishing PDF Text , Last Published date is updated.
![11](https://cloud.githubusercontent.com/assets/7577697/17805964/bbedfce4-6621-11e6-9b20-d9d38fdf6fc4.png)

### Annotation

* To complete Annotations, Metadata must be published. And the steps are as same as metadata to complete annotations and then to publish or reject.
* Similarly on publishing Annotations , the Last published date for annotation is updated and  block looks as:
 
![12](https://cloud.githubusercontent.com/assets/7577697/17805965/bbf3d934-6621-11e6-930e-e410d6b75c8c.png)

* When all the elements(Metadata, PDF Text and Annotation) is once published . Then "Publish All" and "Unpublish All" button is displayed.

![13](https://cloud.githubusercontent.com/assets/7577697/17805966/bbfc9b82-6621-11e6-879b-94a82b3010cb.png)

* On clicking "Unpublish All" button it unpublish each element. And the state of each element goes to "completed".
![14](https://cloud.githubusercontent.com/assets/7577697/17805967/bc12491e-6621-11e6-9d68-af61627fa58e.png)

## Note

* If any one of the above element is edited , it goes to the Draft state.
* If the Text type is "Needs Editing" or "Needs Full Transcription", PDF Text cannot be published.