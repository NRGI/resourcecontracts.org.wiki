
***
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
  concession: [
  {
  license_name: "",
  license_identifier: ""
  }
  ],
  contract_identifier: String,
  language: String,
  country: {
    code: String,
    name: String
  },
  resource_law: Array,
  resource: Array,
  government_entity: [
    {
      entity: String,
      identifier: String
    }
  ],
  type_of_contract: String,
  signature_date: String,
  document_type: String,
  translation_from_original: String,
  translation_parent: String,
  participation_share: String,
  company: [
    {
      name: String,
      jurisdiction_of_incorporation: String,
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
  open_contracting_id: String,
  disclosure_mode: String,
  date_retrieval: String,
  category: Array,
  signature_year: String,
  file_size: Integer,
  show_pdf_text: Integer,
  amla_url: String,
  file_url: String
  total_pages: String,
  parent_document: [
    {
      id: String,
      contract_name: String,
      status: String
    }
  ],
  supporting_contracts:[
    {
      id: String,
      contract_name: String,
      status: String
    }
  ],
}
```

**HTTP GET**

Request

`curl -GET http://rc-elasticsearch.elasticbeanstalk.com/api/contract/1199/metadata`

Response

HTTP Status Code: 200
```
{
  total_pages: "2",
  created_at: "2015-10-06T04:43:51",
  contract_id: "1199",
  resource_raw: [
    "Oil"
  ],
  disclosure_mode: "Corporate",
  type_of_contract: "Concession Agreement",
  concession: [
    {
      license_name: "",
      license_identifier: ""
    }
  ],
  contract_name: "Amendment to Poland Petrobaltic B3 Concession Agreement 1994",
  file_size: 1583692,
  show_pdf_text: 1,
  source_url: "http://www.lotos.pl/1610/grupa_kapitalowa/nasze_spolki/lotos_petrobaltic/koncesje/koncesja_b4",
  open_contracting_id: "ocds-591adf-PL6717919961RC",
  resource: [
    "Oil"
  ],
  contract_identifier: "Poland B3",
  word_file: "https://rc-stage.s3-us-west-2.amazonaws.com/1199/1199-amendment-to-poland-petrobaltic-b3-concession-agreement-1994.txt",
  government_entity: [
    {
      entity: "Ministry of Environment, Natural Resources and Forestry",
      identifier: ""
    }
  ],
  document_type: "Contract",
  file_url: "https://rc-stage.s3-us-west-2.amazonaws.com/1199/1199-amendment-to-poland-petrobaltic-b3-concession-agreement-1994.pdf",
  project_identifier: "B3",
  country: {
    name: "Poland",
    code: "PL"
  },
  category: [
    "rc"
  ],
  date_retrieval: "2015-10-06",
  project_title: "",
  amla_url: "",
  company: [
    {
      jurisdiction_of_incorporation: "PL",
      open_corporate_id: "",
      company_address: "",
      name: "Przedsiębiorstwo Poszukiwań i Eksploatacji Złóż Ropy i Gazu ("
      Petrobaltic
      ")",
      registration_agency: "",
      company_founding_date: "2001-07-30",
      company_number: "0000030965",
      parent_company: "",
      operator: "1",
      participation_share: ""
    }
  ],
  signature_year: "1994",
  language: "pl",
  signature_date: "1994-07-29",
  parent_document: [
    {
      id: "1193",
      contract_name: "Poland Petrobaltic B3 Concession Agreement 1994",
      status: "published"
    }
  ],
  supporting_contracts: []
}

```