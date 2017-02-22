
***
It gives the metadata of contract like contract title, year of signature, country and so on.

**Resource URI**

`/contract/{id}/metadata`
or
`/contract/{open_contracting_id}/metadata`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |An integer that uniquely identifies the contract.   |
|open_contracting_id |A string that uniquely identifies the contract. |

**Response Attribute**

```
{
  id: Integer,
  open_contracting_id: String,
  name: String,
  identifier: String,
  number_of_pages: Integer,
  language: String,
  country: {
    code: String,
    name: String
  },
  resource: Array,
  government_entity: [
    {
      name: String,
      identifier: String
    }
  ],
  contract_type: Array,
  date_signed: String,
  year_signed: Integer,
  type: String,
  participation: [
    {
      company: {
        name: String,
        address: String,
        founding_date: String,
        corporate_grouping: String,
        opencorporates_url: String,
        identifier: {
          id: String,
          creator: {
            name: String,
            spatial: String
          }
        }
      },
      is_operator: Boolean (true or false),
      share: String
    }
  ],
  project: {
    name: String,
    identifier: String
  },
  concession: [
    {
      name: String,
      identifier: String
    }
  ],
  source_url: String,
  amla_url: String,
  publisher: {
	type:string,
	note:string
  },
  retrieved_at: String,
  created_at: String,
  note: String,
  is_associated_document: Boolean (true or false),
  deal_number: String,
  matrix_page: String,
  is_ocr_reviewed: Boolean (true or false),
  is_pages_missing: Boolean (true or false),
  is_annexes_missing: Boolean (true or false),
  is_contract_signed: Boolean (true or false),
  file: [
    {
      url: String,
      byte_size: Integer,
      media_type: String
    },
    {
      url: String,
      media_type: String
    }
  ],
  parent: [
    {
      id: Integer,
      open_contracting_id: String,
      name: String,
      is_published: Boolean
    }
  ]
  associated: [
    {
      id: Integer,
      open_contracting_id: String,
      name: String,
      is_published: Boolean
    }
  ]
}
```
**HTTP GET**

Request

`curl -GET http://end-point-uri/contract/1084/metadata`

Response

HTTP Status Code: 200
```
{
  id: 1084,
  open_contracting_id: "ocds-591adf-PH3030287885RC",
  name: "Johson Gold Mining Corporation - Annex of MPSA No. 139-99-V, 1999",
  identifier: "ph_Paracale-Gold-Project",
  number_of_pages: 22,
  language: "en",
  country: {
    code: "PH",
    name: "Philippines"
  },
  resource: [
    "Copper",
    "Gold",
    "Silver"
  ],
  government_entity: [
    {
      name: "Department of Environment and Natural Resources - Mines and Geosciences Bureau",
      identifier: ""
    }
  ],
  contract_type: [
    "Production or Profit Sharing Agreement"
  ],
  date_signed: "1999-09-20",
  year_signed: 1999,
  type: "Contract Annexe",
  participation: [
    {
      company: {
        name: "Johson Gold Mining Corporation",
        address: "130 Adelita Chico Street Phase II, BF Homes, Parañaque City",
        founding_date: "1994-05-06",
        corporate_grouping: "",
        opencorporates_url: "",
        identifier: {
          id: "Securities and Exchange Commission No. AS094-1117, Tax Identification No. 003-872-699",
          creator: {
            name: "Securities and Exchange Commission",
            spatial: "PH"
          }
        }
      },
      is_operator: true,
      share: 1
    }
  ],
  project: {
    name: "Paracale Gold Project",
    identifier: "ph_Paracale-Gold-Project"
  },
  concession: [
    {
      name: "",
      identifier: ""
    }
  ],
  source_url: "",
  amla_url: "",
  publisher_type: "Government",
  retrieved_at: "",
  created_at: "2015-09-08T11:05:47Z",
  note: "",
  is_associated_document: true,
  deal_number: "",
  matrix_page: "",
  is_ocr_reviewed: true,
  is_pages_missing: null,
  is_annexes_missing: null,
  file: [
    {
      url: "https://rc-stage.s3-us-west-2.amazonaws.com/1084/1084-annexes-mpsa-no-139-99-v.pdf",
      byte_size: 15399294,
      media_type: "application/pdf"
    },
    {
      url: "https://rc-stage.s3-us-west-2.amazonaws.com/1084/1084-annexes-mpsa-no-139-99-v.txt",
      media_type: "text/plain"
    }
  ],
  parent: [
    {
      id: 70,
      open_contracting_id: "ocds-591adf-PH8329561979RC",
      name: "Johson Gold Mining Corporation - MPSA No. 139-99-V, 1999",
      is_published: true
    }
  ],
  associated: []
}
```