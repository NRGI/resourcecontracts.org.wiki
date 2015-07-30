
It gives the metadata of contract like contract title, year of signature, country and so on.

**Resource URI**

`/contracts/{id}/metadata`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |An integer that uniquely identifies the contract.   |


**Response Attribute**

```
{  
   contract_id: String,
   metadata:{  
      contract_name: String,
      contract_identifier:String,
      language:String,
      country:{  
         code:String,
         name:String
      },
      resource: Array,
      government_entity:String,
      government_identifier:String,
      type_of_contract: String,
      signature_date: String,
      document_type: String,
      translation_from_original:String,
      translation_parent:String,
      participation_share: String,
      company:[  
         {  
            name:String0,
            jurisdiction_of_incorporation: String,
            registration_agency: String,
            company_founding_date:String,
            company_address: String,
            company_number: String,
            parent_company: String,
            open_corporate_id: String
         },
         {  
            name: String,
            registration_agency: String,
            company_founding_date: String,
            company_address: String,
            company_number: String,
            parent_company: String,
            open_corporate_id: String
         }
      ],
      license_name: String,
      license_identifier: String,
      project_title: String,
      project_identifier: String,
      source_url: String,
      disclosure_mode:String,
      date_retrieval: String,
      category: Array,
      signature_year: String,
      file_size: Integer,
      amla_url: String,
      file_url: String
      total_pages: String,
   },
   updated_user_name: String,
   updated_user_email: String,
   created_user_name: String,
   created_user_email: String,
   created_at: String,
   updated_at: String
}
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/32/metadata`

Response

HTTP Status Code: 200
```
{  
   contract_id:"32",
   metadata:{  
      contract_name:"Mongolia Contract - Updated",
      contract_identifier:"CI - 1234",
      language:"en",
      country:{  
         code:"NP",
         name:"Nepal"
      },
      resource:[  
         "Base metals",
         "Cobalt"
      ],
      government_entity:"GE - 1",
      government_identifier:"GI - 1",
      type_of_contract:"Service Contract",
      signature_date:"1978-07-20",
      document_type:"Contract",
      translation_from_original:"1",
      translation_parent:"Mongolia - 2",
      participation_share:"1",
      company:[  
         {  
            name:"CN - 1",
            jurisdiction_of_incorporation:"NP",
            registration_agency:"RA - 1",
            company_founding_date:"2001-01-02",
            company_address:"CA - 1",
            company_number:"CN - 1",
            parent_company:"CG - 1",
            open_corporate_id:"OCI - 1"
         },
         {  
            name:"CN - 2",
            registration_agency:"RA - 2",
            company_founding_date:"2002-02-03",
            company_address:"CA - 2",
            company_number:"CN - 2",
            parent_company:"CG - 2",
            open_corporate_id:"OCI - 2"
         }
      ],
      license_name:"CL - Name",
      license_identifier:"CL - Id",
      project_title:"PT - 1",
      project_identifier:"PI - 1",
      source_url:"http://source.com",
      disclosure_mode:"Government",
      date_retrieval:"2012-02-12",
      category:[  
         "rc"
      ],
      signature_year:"1978",
      file_size:69132,
      amla_url:"",
      file_url:"https://rc-demo.s3-us-west-2.amazonaws.com/0f45a8b794e63a6fae66b9a35906df47cda4df85.pdf"
   total_pages:"2",
   },
   updated_user_name:"admin",
   updated_user_email:"admin@nrgi.app",
   created_user_name:"admin",
   created_user_email:"admin@nrgi.app",
   created_at:"2015-07-24T03:35:40",
   updated_at:"2015-07-24T03:42:09"
} 
```