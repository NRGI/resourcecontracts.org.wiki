
At first, while creating contracts publishing block looks as shown below:
 ![0](https://cloud.githubusercontent.com/assets/7577697/16947329/34144794-4dce-11e6-98fc-d59a3fe05733.png)

View of the block after completion of text extraction process from pdf.

![1](https://cloud.githubusercontent.com/assets/7577697/16947357/5f86607e-4dce-11e6-84b3-42786f2cf89c.png)

* All elements(Metadata,PDF Text and Annotations) are in draft state.

### Metadata 
* Initially only metadata is allowed to complete.
![2](https://cloud.githubusercontent.com/assets/7577697/16947402/8c6269b2-4dce-11e6-82eb-84bc87686c23.png)

* After the completion of metadata, either it can either be Published or Rejected using the buttons present.

![3](https://cloud.githubusercontent.com/assets/7577697/16947496/22e8cf8e-4dcf-11e6-9097-6123db722488.png)

* After publishing the metadata, the block looks as shown below:

![5](https://cloud.githubusercontent.com/assets/7577697/16947523/45e4d514-4dcf-11e6-85be-433045c84c94.png)

* Last Published date is updated .
* Metadata also includes the publishing of PDF.
* Now, Metadata is allowed to unpublish and state is published.
* On unpublishing metadata,it goes to "Draft" state as shown below:
![7](https://cloud.githubusercontent.com/assets/7577697/16947701/44b1ce08-4dd0-11e6-8763-ce5adab57fae.png)

* Similarly, after rejecting : state => "Rejected" .

![6](https://cloud.githubusercontent.com/assets/7577697/16947581/a77f858a-4dcf-11e6-8aae-977fb7ac1e67.png)

### PDF Text 

* Choose Text Type: Acceptable .

![9](https://cloud.githubusercontent.com/assets/7577697/16947776/9d9351e0-4dd0-11e6-9c8c-31bc8b684ab9.png)

* When the text type is "Acceptable" and Metadata is in "Published" state, then PDF Text is allowed to complete.

![12](https://cloud.githubusercontent.com/assets/7577697/16947833/fde5dd38-4dd0-11e6-8a14-f3b9e8b53814.png)

* After completion of PDF Text, it can be published or rejected . The steps to complete,publish or reject are  same as metadata.
* After publishing PDF Text , Last Published date is updated.
![13](https://cloud.githubusercontent.com/assets/7577697/16947871/45af71c4-4dd1-11e6-8326-9e37b373bdd6.png)

### Annotation

* To complete Annotations, Metadata must be published. And the steps are as same as metadata to complete annotations and then to publish or reject.
* Similarly on publishing Annotations , the Last published date for annotation is updated and  block looks as:
 
![10](https://cloud.githubusercontent.com/assets/7577697/16947928/95b7bc94-4dd1-11e6-8546-780499af1cc6.png)

* When all the elements(Metadata, PDF Text and Annotation) is once published . Then "Publish All" and "Unpublish All" button is displayed.

![11](https://cloud.githubusercontent.com/assets/7577697/16947963/cee24cfa-4dd1-11e6-9a75-e1001d9d089f.png)

## Note

* If any one of the above element is edited , it goes to the Draft state.
* If the Text type is "Needs Editing" or "Needs Full Transcription", PDF Text cannot be published.