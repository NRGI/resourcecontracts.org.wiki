It searches query term in the all the contracts metadata, annotation and text and returns the results. It also filter the results based on various filter parameters - country, year, resource. It also allows to search in one of the three search groups - metadata, annotation and text. 

**Resource URI**

`/contracts/search?q={query}&country={country_code}&year={year}&resource={resource}&group={group}&sort_by={sort_by}&order={order}&per_page={per_page}&from={from}`

|Parameter|Description   |
|---|---|
|query   | Query text to search for in the contracts metadata, annotation and text. |
|country| Filters the search result by country which can be multiple and is separated by comma  i.e country=NP,US. (Optional)|
|year| Filters the search result by year which can be multiple and is separated by comma i.e year=2010,2011. (Optional)|
|resource| Filters the search result by resource which can be multiple and is separated by comma i.e year=coal,oil. (Optional)|
|group| Search group to search the Query text, could be one or all of the following options - metadata, annotation, and text|
|sort_by|It sorts the result according to country or year.(Optional)|
|order|It order the result in ascending or descending.(optional) |
|per_page|It limit the search.Default is 1000.|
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
      country: String,
      file_size: Integer,
      language: String,
      group: Array,
      text: String,
      annotations: String,
      metadata: String
   }],
   per_page: Integer,
   total: Integer,
   from: Integer
}
```
**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/search?q=mongolia&type=metadata,text`

Response

HTTP Status Code 200

```
{  
   "country":[  
      "NP"
   ],
   "year":[  
      "1978"
   ],
   "result":[  
      {  
         "contract_id":"32",
         "contract_name":"Mongolia Contract - Updated",
         "signature_year":"1978",
         "country":"NP",
         "file_size":69132,
         "language":"en",
         "type":[  
            "Text",
            "Metadata"
         ],
         "text":"INVESTMENT AGREEMENT - 1 BETWEEN THE GOVERNMENT OF MONGOLIA<\/strong> AND IVANHOE MINES MONGOLIA<\/strong> INC LLC AND IVANHOE MINES LTD AND RIO TINTO INTERNATIONAL HOLDINGS LIMITED INVESTMENT AGREEMENT\nIn accordance",
         "annotations":""
      }
   ],
   "per_page":1,
   "total":1,
   "from":0
}

