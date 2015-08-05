It provides the contract pdf search result for the given contract. 

**Resource URI**

`/contract/{id}/searchtext?q={query}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|id   |An Integer that uniquely identifies this Contract.|
|query| Query string to search in pdf text.|

**Response Attribute**

```
{
   results: [{  
      page_no: Integer,
      text: String
   }],
   total:Integer
}
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/pdfsearch?q=mongolia&contract_id=32`

Response

HTTP Status Code 200


```

Need to update 
