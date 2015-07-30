Table: *contract*

Field Name | Data Type | Remarks
--------------- | -------------- | -------------
id | INT | 
metadata | JSON | Need to define the json content see #25 
file | TEXT | link to the pdf file in the S3
filehash | VARCHAR (100) | SHA1 of the pdf file 
created_datetime | DATETIME | 
last_updated_datetime | DATETIME | 
user_id | INT |  created_by user

Table: *contract_pages*

When the contract pdf document is processed, it's split into individual pages and named according to the page number. We can easily access the page file based on the page number. 

Field Name | Data Type | Remarks
--------------- | -------------- | -------------
id | INT | 
contract_id | INT | 
page_no | INT | Page number of the page (starts with 1 to the total number of pages)
text | TEXT | text/html content of the pdf page
created_datetime | DATETIME | 
last_updated_datetime | DATETIME | 

Table: *contracts* 

Field Name | Data Type | Remarks
--------------- | -------------- | -------------
id | INT | 
contract_id | INT | 
annotation | JSON | Details of the annotation (containing the position, and other details) http://docs.annotatorjs.org/en/v1.2.x/annotation-format.html
created_datetime | DATETIME | 
last_updated_datetime | DATETIME | 
user_id | INT | created_by user




