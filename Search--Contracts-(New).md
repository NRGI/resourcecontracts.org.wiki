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
  total: integer,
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
      is_ocr_reviewed: Integer,
      group: Array,
      text: String,
      annotations: String,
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

`curl -GET "http://end-point-uri/contracts/search?q=co&group=metadata,annotations&year=2006&from=0&per_page=25"`

Response

HTTP Status Code 200

```
{
  "total": 2,
  "country": [
    "CD"
  ],
  "year": [
    2006
  ],
  "resource": [
    "Cobalt",
    "Copper"
  ],
  "results": [
    {
      "id": 1359,
      "open_contracting_id": "ocds-591adf-CD5243111554RC",
      "name": "DRC, G\u00e9camines, COVEC [COMILU] - Luisha - JVA, 2006",
      "year_signed": 2006,
      "contract_type": [
        "Joint Venture Agreement"
      ],
      "resource": [
        "Cobalt",
        "Copper"
      ],
      "country_code": "CD",
      "language": "fr",
      "category": [
        "rc"
      ],
      "is_ocr_reviewed": 1,
      "group": [
        "Metadata"
      ],
      "text": "",
      "annotations": "",
      "metadata": " B.P. 450, Lubumbashi, DRC 453 -1 China<\/strong> National"
    },
    {
      "id": 1381,
      "open_contracting_id": "ocds-591adf-CD7534919628RC",
      "name": "DRC, Sodimico, Western Mining - Kimpe Sud-Nord et Interm\u00e9diaire - JVA, 2006",
      "year_signed": 2006,
      "contract_type": [
        "Joint Venture Agreement"
      ],
      "resource": [
        "Cobalt",
        "Copper"
      ],
      "country_code": "CD",
      "language": "fr",
      "category": [
        "rc"
      ],
      "is_ocr_reviewed": 1,
      "group": [
        "Metadata"
      ],
      "text": "",
      "annotations": "",
      "metadata": " Street Xining, Qinghai Beijing, China<\/strong> -1 Kimpe Sud"
    }
  ],
  "contract_type": [
    "Joint Venture Agreement"
  ],
  "company_name": {
    "1": "China National Overseas Engineering Corporation",
    "0": "G\u00e9n\u00e9rale des Carri\u00e8res et des Mines",
    "2": "Soci\u00e9t\u00e9 de D\u00e9veloppement Industriel et Minier du Congo",
    "3": "Western MIning Sprl"
  },
  "corporate_group": [],
  "from": "0",
  "per_page": "25"
}
```