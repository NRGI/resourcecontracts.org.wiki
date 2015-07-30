It provide the text of contract according to page.

**Resource URI**

`/contracts/{id}/text/{page_no}/page`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |A 34 character string that uniquely identifies this Contract.   |
|page_no|A 34 character string that uniquely identifies this contract Text Page.|

**Response Attribute**

```
{  
   "metadata":{  
      "contract_name": String,
      "country":{  
         "code": String,
         "name": String
      },
      "resource": Array,
      "signature_date": String,
      "category": Array,
      "file_size": Integer,
      "file_url": String,
      "signature_year": String
   },
   "page_no": Integer,
   "contract_id": Integer,
   "text": String,
   "pdf_url": String
}
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/32/text/1/page`

Response

HTTP Status Code 200

```
{  
   "metadata":{  
      "contract_name":"Mongolia Contract - Updated",
      "country":{  
         "code":"NP",
         "name":"Nepal"
      },
      "resource":[  
         "Base metals",
         "Cobalt"
      ],
      "signature_date":"1978-07-20",
      "category":[  
         "rc"
      ],
      "file_size":69132,
      "file_url":"https:\/\/rc-demo.s3-us-west-2.amazonaws.com\/0f45a8b794e63a6fae66b9a35906df47cda4df85.pdf",
      "signature_year":"1978"
   },
   "page_no":1,
   "contract_id":32,
   "text":"INVESTMENT AGREEMENT - 1<\/div> <\/div> BETWEEN<\/div> 
   <\/div> 
   THE GOVERNMENT OF MONGOLIA<\/span><\/div> 
   AND<\/div> 
   IVANHOE MINES MONGOLIA INC LLC<\/div> 
   AND<\/div> 
   IVANHOE MINES LTD<\/div> 
   AND<\/div> 
   RIO TINTO INTERNATIONAL<\/span> HOLDINGS LIMITED<\/div> 

   <\/div>",
   "pdf_url":"https:\/\/rc-demo.s3-us-west-2.amazonaws.com\/32\/1.pdf"
}