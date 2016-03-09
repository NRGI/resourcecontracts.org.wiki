It searches query term in the all the contracts metadata, annotation and text and returns the results. It also filters the results based on various filter parameters like country, year, resource. It also allows to search in one of the three search groups - metadata, annotation and text. 

**Resource URI**

`/contracts/search?q={query}&country={country_code}&year={year}&resource={resource}&group={group}&sort_by={sort_by}&order={order}&per_page={per_page}&from={from}`

|Parameter|Description   |
|---|---|
|query   | Query text to search for in the contracts metadata, annotation and text. |
|country| Filters the search result by country which can be multiple and is separated by comma  i.e country=NP,US. (Optional)|
|year| Filters the search result by year which can be multiple and is separated by comma i.e year=2010,2011. (Optional)|
|resource| Filters the search result by resource which can be multiple and is separated by comma i.e year=coal,oil. (Optional)|
|group| Search group to search the Query text, could be one or all of the following options - metadata, annotation, and text. Its mandatory. i.e /contracts/search?group=annotations,text&q={query}|
|contract_type| It filters the result according to contract type. |
|company_name| It filters the result according to the company name. |
|corporate_group| It filters the results according to corporate group. |
|sort_by|It sorts the result according to contract name , contract type , resource , country and year.(Optional)|
|order|It order the result in ascending (asc) or descending (desc).(optional) |
|per_page|It limit the search.Default is 25.|
|from|Offset of next page result.Default is 0.|

**Response Attribute**

```
{
  total: Integer,
  country: Array,
  year: Array,
  resource: Array,
  results: [
    {
      id: Integer,
      open_contracting_id: String,
      name: String,
      year_signed: Integer,
      contract_type: Array,
      resource: Array,
      country_code: String,
      language: String,
      category: Array,
      is_ocr_reviewed: Boolean (true or false),
      group: Array,
      text: String,
      annotations: Array,
      metadata: String
    },
  contract_type: Array,
  company_name: Array,
  corporate_group: Array,
  from: Integer,
  per_page: Integer
}
```
**HTTP GET**

Request

`curl -GET "http://end-point-uri/contracts/search?group=metadata,annotations,text&country_code=ph&per_page=2"`

Response

HTTP Status Code 200

```
{
  total: 93,
  country: [
    "PH"
  ],
  year: [
    1999,
    2001
  ],
  resource: [
    "Copper",
    "Gold",
    "Silver"
  ],
  results: [
    {
      id: 1084,
      open_contracting_id: "ocds-591adf-PH3030287885RC",
      name: "Johson Gold Mining Corporation - Annex of MPSA No. 139-99-V, 1999",
      year_signed: 1999,
      contract_type: [
        "Production or Profit Sharing Agreement"
      ],
      resource: [
        "Copper",
        "Gold",
        "Silver"
      ],
      country_code: "PH",
      language: "en",
      category: [
        "rc"
      ],
      is_ocr_reviewed: true,
      group: [ ],
      text: "",
      annotations: [],
      metadata: ""
    },
    {
      id: 1185,
      open_contracting_id: "ocds-591adf-PH6493643447RC",
      name: "Rapu-Rapu Minerals, Incorporated - MPSA No. 168-2001-V, 2001",
      year_signed: 2001,
      contract_type: [
        "Production or Profit Sharing Agreement"
      ],
      resource: [
        "Copper",
        "Gold"
      ],
      country_code: "PH",
      language: "en",
      category: [
        "rc"
      ],
      is_ocr_reviewed: false,
      group: [ ],
      text: "",
      annotations: [],
      metadata: ""
    }
  ],
  contract_type: [
    "Production or Profit Sharing Agreement"
  ],
  company_name: [
    "Johson Gold Mining Corporation",
    "Rapu-Rapu Minerals Incorporated"
  ],
  corporate_group: [ ],
  from: 0,
  per_page: "2"
}
```