It provides the result of search in pdf text.

**Resource URI**

`/contracts/pdfsearch?q={search_text}&contract_id={contract_id}`

**Resource Properties**

|Parameter|Description   |
|---|---|
|contract_id   |An Integer that uniquely identifies this Contract.   |
|search_text|String which is used to search in pdf text.|

**Response Attribute**

```
[
   {
      page_no: Integer,
      contract_id: Integer,
      text: String
   }
]
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/pdfsearch?q=mongolia&contract_id=32`

Response

HTTP Status Code 200


```
[  
   {  
      page_no:1,
      contract_id:32,
      text:"INVESTMENT AGREEMENT - 1 BETWEEN THE GOVERNMENT OF MONGOLIA AND"
   },
   {  
      page_no:2,
      contract_id:32,
      text:"INVESTMENT AGREEMENT In accordance with Article 29 of the Minerals Law of Mongolia (hereinafter referred to as the “Minerals Law”), Resolution Number 40 dated 4 December 2008 and"
   }
]
