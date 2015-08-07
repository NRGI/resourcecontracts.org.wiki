It gives all the contracts in the system with the basic metadata. The purpose is to do the listing of the contracts. It will allow basic optional filters for different subsites like for OLC,RC or for specific country. The filter will be limited to country, year and category (OLC or RC). 

`TODO: Need to implement pagination and filter`

**Resource URI**

`/contracts?country={country_code}&year={year}&resource={resource}&category={category}&sort_by={sort_by}&order={order}&per_page={per_page}&from={from}`

|Parameter|Description   |
|---|---|
|country| Filters the search result by country which can be multiple and is separated by comma  i.e country=NP,US. (Optional)|
|year| Filters the search result by year which can be multiple and is separated by comma i.e year=2010,2011. (Optional)|
|resource| Filters the search result by resource which can be multiple and is separated by comma i.e year=coal,oil. (Optional)|
|sort_by|It sorts the result according to country or year.(Optional)|
|order|It order the result in ascending or descending.(optional) |
|per_page|It limit the search.Default is 1000.|
|from|Offset of next page result.Default is 0.|

**Response Attributes**

```
{   
   results: [{  
      contract_id: String,
      contract_name: String,
      country: String,
      country_code: String,
      signature_year: Integer,
      resources: Array,
      language: String,
      category: Array (OLC or RC),
      file_size: Integer
   }],
   per_page: Integer,
   total: Integer,
   from: Integer
}
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts`

Response

HTTP Status Code 200

```
{   
   results: [{  
      contract_id: 12,
      contract_name: "Contract 1",
      country: "Liberia",
      country_code: "LI",
      signature_year: 2012,
      resources: ["coal","oil"],
      language: "EN",
      category: ["OLC"],
      file_size: 22100
   },
   {  
      contract_id: 13,
      contract_name: "Contract 2",
      country: "Kenya",
      country_code: "KE",
      signature_year: 2013,
      resources: ["Oil"],
      language: "EN",
      category: ["RC"],
      file_size: 301092
   }],
   per_page: 10,
   total: 2,
   from: 0
}