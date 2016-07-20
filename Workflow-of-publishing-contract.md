
At first, while creating contracts publishing block looks as shown below:
 ![1](https://cloud.githubusercontent.com/assets/7577697/16981562/de95cda2-4e8a-11e6-9c9c-39f2f7032238.png)

View of the block after completion of text extraction process from pdf.

![2](https://cloud.githubusercontent.com/assets/7577697/16981563/dee9e202-4e8a-11e6-88a2-476a1f4276b4.png)

* All elements(Metadata,PDF Text and Annotations) are in draft state.

### Metadata 
* Initially only metadata is allowed to complete.
![3](https://cloud.githubusercontent.com/assets/7577697/16981564/deedbbfc-4e8a-11e6-8faf-93fb6c74c071.png)

* After the completion of metadata, either it can either be Published or Rejected using the buttons present.

![4](https://cloud.githubusercontent.com/assets/7577697/16981566/deeef15c-4e8a-11e6-9c8a-96e80401f819.png)

* After publishing the metadata, the block looks as shown below:

![5](https://cloud.githubusercontent.com/assets/7577697/16981565/deeec952-4e8a-11e6-80a3-08f30249baf7.png)

* Last Published date is updated .
* Metadata also includes the publishing of PDF.
* Now, Metadata is allowed to unpublish and state is published.
* On unpublishing metadata,it goes to "Draft" state as shown below:

![6](https://cloud.githubusercontent.com/assets/7577697/16981567/deef81ee-4e8a-11e6-8885-3ac3100fb585.png)

* Similarly, after rejecting : state => "Rejected" .

![7](https://cloud.githubusercontent.com/assets/7577697/16981568/df2428e0-4e8a-11e6-8497-0ff6cfd78f43.png)

### PDF Text 

* Choose Text Type: Acceptable .

![8](https://cloud.githubusercontent.com/assets/7577697/16981569/df41a104-4e8a-11e6-93dd-9c1cf4b2aeff.png)

* When the text type is "Acceptable" and Metadata is in "Published" state, then PDF Text is allowed to complete.

![9](https://cloud.githubusercontent.com/assets/7577697/16981570/df44d8f6-4e8a-11e6-81a9-bf9d82537f25.png)

* After completion of PDF Text, it can be published or rejected . The steps to complete,publish or reject are  same as metadata.
* After publishing PDF Text , Last Published date is updated.
![10](https://cloud.githubusercontent.com/assets/7577697/16981571/df4e78c0-4e8a-11e6-824e-8391610d9f6d.png)

### Annotation

* To complete Annotations, Metadata must be published. And the steps are as same as metadata to complete annotations and then to publish or reject.
* Similarly on publishing Annotations , the Last published date for annotation is updated and  block looks as:
 
![11](https://cloud.githubusercontent.com/assets/7577697/16981573/df55e434-4e8a-11e6-81ad-e728ca69b2e9.png)

* When all the elements(Metadata, PDF Text and Annotation) is once published . Then "Publish All" and "Unpublish All" button is displayed.

![12](https://cloud.githubusercontent.com/assets/7577697/16981572/df54588a-4e8a-11e6-82dd-e0ec12366be1.png)


## Note

* If any one of the above element is edited , it goes to the Draft state.
* If the Text type is "Needs Editing" or "Needs Full Transcription", PDF Text cannot be published.