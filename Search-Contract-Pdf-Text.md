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

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contract/44/searchtext?q=petroleum`

Response

HTTP Status Code 200


```
{  
   total:46,
   results:[  
      {  
         page_no:1,
         contract_id:44,
         text:"Petroleum Agreement For the Development and Production of Petroleum in Cakran-Mollaj Field dated 8 August, 2007 - between - Albpetrol Sh.A. - and - Stream Oil & Gas Limited "
      },
      {  
         page_no:25,
         contract_id:44,
         text:"- 23 - 12.4 Contractor shall endeavour to achieve the efficient use and safe development for and production of Petroleum and optimise the ultimate economic recovery of Petroleum"
      },
     .
     .
     .
   ]
}
```