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
   "total":2,
   "per_page":25,
   "from":"0",
   "country":{  
      "1":"CO",
      "0":"KH"
   		},
   "year":[  
      2006
   ],
   "resource":{  
      "1":"Hydrocarbons",
      "0":"Teak (Tectona grandis)"
   },
   "results":[  
      {  
         "contract_id":1025,
         "contract_name":"Global Agricultural Development (Cambodia) Co Ltd_Cambodia",
         "signature_year":2006,
         "contract_type":"Concession",
         "resource":[  
            "Teak (Tectona grandis)"
         ],
         "country":"KH",
         "file_size":512637,
         "language":"en",
         "group":[  
            "Metadata"
         ],
         "text":"",
         "annotations":"",
         "metadata":") Co<\/strong>"
      },
      {  
         "contract_id":776,
         "contract_name":"ANH, Harken - Colombia, 2006",
         "signature_year":2006,
         "contract_type":"Service Contract",
         "resource":[  
            "Hydrocarbons"
         ],
         "country":"CO",
         "file_size":289135,
         "language":"en",
         "group":[  
            "Metadata"
         ],
         "text":"",
         "annotations":"",
         "metadata":" CO<\/strong>"
      }
   ],
   "contract_type":[  
      "Concession",
      "Service Contract"
   ],
   "company_name":[  
      "Global Agricultural Development (Cambodia) Co"
   ],
   "corporate_group":[  

   ]
   
}

```