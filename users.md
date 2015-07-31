Table: *users*

Field Name | Data Type | Remarks
--------------- | -------------- | -------------
id | INT | Auto increment ID
name | VARCHAR | Full Name
email | VARCHAR | Email Address
password | VARCHAR | Password
remember_token |VARCHAR | Login remember token
organization |VARCHAR | Organization Name
status | ENUM | User activation status [options - true = activated, false = not activated]
country | JSON | Multiple country codes for country admin
created_at | TIMESTAMP | User created date time
updated_at | TIMESTAMP | User updated date time