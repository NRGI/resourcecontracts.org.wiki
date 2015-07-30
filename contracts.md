Table: *contract*

Field Name | Data Type | Remarks
--------------- | -------------- | -------------
id | INT | Unique auto incremental value
metadata | JSON | 
file | TEXT |  Pdf File Name
filehash | VARCHAR (100) | MD5 hash of pdf file
created_datetime | TIMESTAMP | Created date time of the contract
last_updated_datetime | TIMESTAMP | last updated date time of the contract
user_id | INT |  ID of user who created the contract
updated_by | INT |  ID of user who last updated the contract
pdf_structure | ENUM | Pdf structure type  options draft|completed|published|rejected
textType | INT | Pdf Text updated by user [option 1=Acceptable, 2=Needs editing, 3=Needs full transcription]
metadata_status |ENUM | Metadata update status [options draft, completed, published, rejected]
text_status |ENUM | Pdf text update status [options draft, completed, published, rejected]
pdf_process_status |ENUM | Pdf Processing status [options 0=pipeline, 1=processing, 2=completed, 3=failed]
mturk_status |ENUM | Mechanical Turk processing status [options null=mturk not required 1=sent to mturk, 2=mturk completed