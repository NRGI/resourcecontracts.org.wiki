It provide all the contract .

**Resource URI**

`/contracts`

**Response Attributes**

```
[  
   {  
      contract_id: String,
      contract_name: String,
      language: String,
      file_size: Integer,
      signature_date: String
   }
]
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts`

Response

HTTP Status Code 200

```
[  
   {  
      contract_id:"13",
      contract_name:"Smaple Contract",
      language:"fr",
      file_size:54932,
      signature_date:null
   }
]