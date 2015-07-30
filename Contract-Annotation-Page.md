It provide the annotations according to page.

**Resource URI**

`contracts/{id}/page/{page_no}/annotations`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |A 34 character string that uniquely identifies this Contract.   |
|page_no|A 34 character string that uniquely identifies this contract Annotation Page.|

Response Attribute

```
{  
   metadata:{  
      contract_name: String,
      country:{  
         code: String,
         name: String
      },
      resource: Array ,
      signature_date: String,
      category: Array,
      file_size: Integer,
      file_url: String,
      signature_year: String
   },
   rows:[  
      {  
         ranges:[  
            {  
               start: String,
               startOffset: Integer,
               end: String,
               endOffset: Integer
            }
         ],
         quote: String,
         text: String,
         tags: Array,
         category: Integer,
         contract_id: Integer,
         page_no: Integer,
         id: Integer
      },
      
   ],
   total:Integer
}
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/32/page/1/annotations`

Response

HTTP Status Code 200

```
{  
   metadata:{  
      contract_name:"Mongolia Contract - Updated",
      country:{  
         code:"NP",
         name:"Nepal"
      },
      resource:[  
         "Base metals",
         "Cobalt"
      ],
      signature_date:"1978-07-20",
      category:[  
         "rc"
      ],
      file_size:69132,
      file_url:"https://rc-demo.s3-us-west-2.amazonaws.com/0f45a8b794e63a6fae66b9a35906df47cda4df85.pdf",
      signature_year:"1978"
   },
   rows:[  
      {  
         ranges:[  
            {  
               start:"/div[1]/div[2]/div[1]/div[4]",
               startOffset:19,
               end:"/div[1]/div[2]/div[1]/div[4]",
               endOffset:27
            }
         ],
         quote:"MONGOLIA",
         text:"country",
         tags:[  

         ],
         category:"Country",
         contract_id:32,
         page_no:1,
         id:30
      },
      {  
         ranges:[  
            {  
               endOffset:24,
               start:"/div[1]/div[2]/div[1]/div[10]",
               end:"/div[1]/div[2]/div[1]/div[10]",
               startOffset:11
            }
         ],
         quote:"INTERNATIONAL",
         text:"International",
         tags:[  
            "Local-Company-Name"
         ],
         contract_id:32,
         page_no:1,
         category:"Legal Enterprise Identifier",
         id:27
      }
   ],
   total:2
}