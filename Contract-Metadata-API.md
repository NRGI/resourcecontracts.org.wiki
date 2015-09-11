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
   created_at: String,
   contract_name: String,
   concession: Array,    
   contract_identifier:String,
   language: String,
   country: {  
      code: String,
      name: String
   },
   resource_law: Array,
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
   parent_document: Array,
   supporting_contracts: Array
   
}
```

**HTTP GET**

Request

`curl -GET http://rc-elasticsearch.elasticbeanstalk.com/api/contract/1025/metadata`

Response

HTTP Status Code: 200
```
{
      total_pages: "7",
      created_at: "2015-08-26T09:45:04",
      contract_id: "1025",
      resource_raw: [
            "Teak (Tectona grandis)"
            ],
      disclosure_mode: "",
      type_of_contract: "Concession",
      contract_name: "Global Agricultural Development (Cambodia) Co Ltd_Cambodia",
      concession: [
            {
            license_name: null,
            license_identifier: ""
            }
            ],
      file_size: 512637,
      government_identifier: "",
      source_url: "",
      resource: [
            "Teak (Tectona grandis)"
            ],
      translation_from_original: "",
      contract_identifier: null,
      word_file: "https://rc-stage.s3-us-west-2.amazonaws.com/1025/1025-global-agricultural-development-cambodia-co-ltd-cambodia.txt",
      government_entity: "The Ministry of Agriculture, Forestry and Fisheries",
      file_url: "https://rc-stage.s3-us-west-2.amazonaws.com/1025/1025-global-agricultural-development-cambodia-co-ltd-cambodia.pdf",
      document_type: "",
      country: {
            name: "Cambodia",
            code: "KH"
            },
      translation_parent: "",
      project_identifier: "",
      category: [
            "olc"
            ],
      date_retrieval: null,
      project_title: null,
      documentcloud_url: "",
      amla_url: "",
      company: [
            {
            jurisdiction_of_incorporation: "",
            open_corporate_id: "",
            company_address: "",
            name: "Global Agricultural Development (Cambodia) Co",
            registration_agency: "",
            company_founding_date: null,
            company_number: "",
            parent_company: "",
            operator: "",
            participation_share: ""
            }
            ],
      signature_year: 2006,
      language: "en",
      signature_date: "2006-03-15",
      parent_document: [ ],
      supporting_contracts: [ ]
}
```