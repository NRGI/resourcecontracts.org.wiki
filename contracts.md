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

