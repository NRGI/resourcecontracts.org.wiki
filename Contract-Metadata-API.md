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

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/contract/44/metadata`

Response

HTTP Status Code: 200
```
{  
   contract_id:"44",
   disclosure_mode:"Corporate",
   type_of_contract:"",
   concession:[  
      {  
         license_name:"demo license ",
         license_identifier:"09876"
      }
   ],
   contract_name:"Petroleum Agreement for the Development and Production of Petroleum in Cakran-Mollaj Field",
   file_size:844236,
   government_identifier:"",
   source_url:"",
   resource:[  
      "Aluminium",
      "Base metals",
      "Bauxite"
   ],
   contract_identifier:"",
   word_file:"https://rc-demo.s3-us-west-2.amazonaws.com/44/55010c755f0f681c00bc0f537a1945b313d08b53.docx",
   government_entity:"",
   document_type:"Contract",
   file_url:"https://rc-demo.s3-us-west-2.amazonaws.com/44/55010c755f0f681c00bc0f537a1945b313d08b53.pdf",
   translation_parent:"",
   country:{  
      name:"United States",
      code:"US"
   },
   project_identifier:"12345",
   category:[  
      "rc"
   ],
   date_retrieval:"2015-08-10",
   project_title:"abc ",
   amla_url:"",
   company:[  
      {  
         jurisdiction_of_incorporation:"CM",
         open_corporate_id:"",
         company_address:"",
         name:"Abc pvt ltd",
         registration_agency:"",
         company_founding_date:"2015-08-10",
         company_number:"",
         parent_company:"",
         operator:"1",
         participation_share:"1"
      }
   ],
   signature_year:"2015",
   language:"en",
   signature_date:"2015-08-10",
   total_pages:"57",
   created_at:"2015-08-10T04:08:41"
}

```