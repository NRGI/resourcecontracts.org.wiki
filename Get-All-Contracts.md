It gives all the contracts in the system with the basic metadata. The purpose is to do the listing of the contracts. It will allow basic optional filters for different sub-sites like for OLC,RC or for specific country. The filter will be limited to country code, year and category (OLC or RC). 


**Resource URI**

`/contracts?country_code={country_code}&year={year}&resource={resource}&category={category}&sort_by={sort_by}&order={order}&per_page={per_page}&from={from}`

|Parameter|Description   |
|---|---|
|country_code| Filters the search result by country i.e country_code=cd. (Optional)|
|year| Filters the search result by year  i.e year=2005 (Optional)|
|resource| Filters the search result by resource i.e resource=coal. The parameter to be passed is case sensitive Eg. contracts?resource=Gold  (Optional). |
|sort_by|It sorts the result according to country or year.(Optional) Eg. contracts?resource=Gold&&sort_by=country |
|order|It orders the result in asc(ascending) or desc(descending).Default is asc(ascending).(optional). Eg. contracts?sort_by=country&&order=desc |
|per_page|It limit the search.Default is 25. Eg. contracts?sort_by=country&per_page=10 |
|from|Offset of next page result.Default is 0. Eg. contracts?sort_by=country&per_page=10&from=20 |

**Response Attributes**

```
{   
   results: [{  
      contract_id: Integer,
      contract_name: String,
      country: String,
      country_code: String,
      signature_date: Integer,
      contract_type: String,
      language: String,
      resources: Array, 
      category: Array (OLC or RC),
      file_size: Integer
   }],
   per_page: Integer,
   total: Integer,
   from: Integer
}
```

**HTTP GET**

*Default Request*


`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/contracts`

Response

HTTP Status Code 200

```
{  
   total:2,
   per_page:25,
   from:0,
   results:[  
     
      {  
         contract_id:32,
         contract_name:"Mongolia Contract - Updated",
         country:"Nepal",
         country_code:"NP",
         signature_year:"1978",
         language:"en",
         resources:[  
            "Base metals",
            "Cobalt"
         ],
         file_size:69132,
         category:[  
            "rc"
         ]
      },
      {  
         contract_id:44,
         contract_name:"Petroleum Agreement for the Development and Production of Petroleum in Cakran-Mollaj Field",
         country:"United States",
         country_code:"US",
         signature_year:"2015",
         language:"en",
         resources:[  
            "Aluminium",
            "Base metals",
            "Bauxite"
         ],
         file_size:844236,
         category:[  
            "rc"
         ]
      }

   ]
}
```

*Parameterized Request*

Response

HTTP Status Code 200

 `curl -XGET http://rc-site-demo.elasticbeanstalk.com/api/contracts?country_code=us&year=2015&resource=bauxite&category=rc&sort_by=country&per_page=25&from=0`


```
{  
   total:1,
   per_page:25,
   from:0,
   results:[  
      {  
         contract_id:44,
         contract_name:"Petroleum Agreement for the Development and Production of Petroleum in Cakran-Mollaj Field",
         country:"United States",
         country_code:"US",
         signature_year:"2015",
         language:"en",
         resources:[  
            "Aluminium",
            "Base metals",
            "Bauxite"
         ],
         file_size:844236,
         category:[  
            "rc"
         ]
      }
   ]
}
```