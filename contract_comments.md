Table: *contract_comments*

Field Name | Data Type | Remarks
--------------- | -------------- | -------------
id | INT | Unique auto incremental value
contract_id | INT | ID of Contract
message | TEXT | Comment added by user
user_id | INT | ID of user
type | ENUM | Type of comment [options - metadata, text, annotation]
created_at | TIMESTAMP | Comment created date
updated_at | TIMESTAMP |  Comment updated date
action | ENUM | Comment for different type of action [options draft, completed, rejected, published]
