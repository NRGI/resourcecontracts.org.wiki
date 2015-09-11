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
|sort_by|It sorts the result according to country or year.(Optional)|
|order|It order the result in ascending (asc) or descending (desc).(optional) |
|per_page|It limit the search.Default is 25.|
|from|Offset of next page result.Default is 0.|

**Response Attribute**

```
{  
   country: Array,
   year: Array,
   resource: Array
   results: [{  
      contract_id: String,
      contract_name:String,
      signature_year: String,
      contract_type: String,
      resource: Array 
      country: String,
      file_size: Integer,
      language: String,
      group: Array,
      text: String,
      annotations: String,
      metadata: String
   }],
   contract_type: Array,
   company_name: Array,
   corporate_group: Array, 
   per_page: Integer,
   total: Integer,
   from: Integer
}
```
**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/contracts/search?q=Petroleum&group=text,metadata,annotations&country=us&resource=bauxite&from=0&per_page=25`

Response

HTTP Status Code 200

```
{  
 
   "country":[  
      "US"
   ],
   "year":[  
      "2015"
   ],
   "resource":[  
      "Aluminium",
      "Base metals",
      "Bauxite"
   ],
   "result":[  
      {  
         "contract_id":"44",
         "contract_name":"Petroleum Agreement for the Development and Production of Petroleum in Cakran-Mollaj Field",
         "signature_year":"2015",
         "country":"US",
         "file_size":844236,
         "language":"en",
         "group":[  
            "Text",
            "Metadata",
            "Annotation"
         ],
         "text":"Petroleum<\/strong> Agreement\nFor the Development and Production of Petroleum<\/strong> in\nCakran-Mollaj Field\ndated 8 August, 2007\n\n- between -\n\nAlbpetrol Sh.A.\n\n- and -\n\nStream Oil & Gas Limited\n\n\f -8-\n\n1.58 \"US $\" or",
         "annotations":" Petroleum<\/strong>",
         "metadata":" Petroleum<\/strong>"
      }
   ],
   "total":1,
   "per_page":25,
   "from":0
}
```