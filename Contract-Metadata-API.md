
It gives the metadata of contract like contract title, year of signature, country and so on.

**Resource URI**

`/contract/{id}/metadata`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |An integer that uniquely identifies the contract.   |


**Response Attribute**

```
{  
   contract_id: Integer,
   contract_name: String,
   contract_identifier:String,
   language: String,
   country: {  
      code: String,
      name: String
   },
   resource: Array,
   government_entity: String,
   government_identifier: String,
   type_of_contract: String,
   signature_date: String,
   document_type: String,
   translation_from_original: String,
   translation_parent: String,
   participation_share: String,
   company: [{  
      name: String,
      jurisdiction_of_incorporation: String,
      registration_agency: String,
      company_founding_date: String,
      company_address: String,
      company_number: String,
      parent_company: String,
      open_corporate_id: String
   }],
   license_name: String,
   license_identifier: String,
   project_title: String,
   project_identifier: String,
   source_url: String,
   disclosure_mode: String,
   date_retrieval: String,
   category: Array,
   signature_year: String,
   file_size: Integer,
   amla_url: String,
   file_url: String
   total_pages: String,
   created_at: String
}
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/32/metadata`

Response

HTTP Status Code: 200
```
{  
   Need to update this after update
}
```