It gives all the annotations for the given contract, there is a page filter option to filter the annotations for the given page only. 

**Resource URI**

`contract/{id}/annotations?page={page_no}`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |A integer that uniquely identifies this Contract.   |
|page_no| Optional page number, to display the annotation for given page number.|

Response Attribute
```
** In case of Text Annotations. **
{
  results: [{  
      contract_id: Integer,
      id: Integer
      quote: String,
      text: String,
      tags: Array,
      category: String,
      page_no: Integer,
      ranges: [{  
         start: String,
         startOffset: Integer,
         end: String,
         endOffset: Integer
      }]
   }],
   total:Integer
}
```

```
** In case of PDF Annotations. **
{
  results: [{  
      contract_id: Integer,
      id: Integer
      quote: String,
      text: String,
      tags: Array,
      category: String,
      page_no: Integer,
      shapes: [{  
         type: String,
         geometry: {
               x: Float,
               width: Float,
               y: Float,
               height: Float
               }]
         }],
   total:Integer
}
```


**HTTP GET**

*Default Request*

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/contract/44/annotations`

Response

HTTP Status Code 200

```
{  
   total:2,
   result:[  
      {  
         contract_id:44,
         id:"33",
         quote:"Petroleum",
         text:"petroleum",
         tags:[  
            "Local-Company-Name",
            "Company-structure"
         ],
         category:"Legal Enterprise Identifier",
         page_no:1,
         ranges:[  
            {  
               start:"/div[1]/div[2]/div[1]/div[1]",
               startOffset:0,
               end:"/div[1]/div[2]/div[1]/div[1]",
               endOffset:9
            }
         ]
      },
      {  
         contract_id:44,
         id:"34",
         quote:"Petroleum Operations",
         text:"operations",
         tags:[  
            "Location-longitude-and-latitude"
         ],
         category:"Name of company executing the document and composition of the shareholders",
         page_no:5,
         ranges:[  
            {  
               start:"/div[1]/div[2]/div[1]/div[9]",
               startOffset:50,
               end:"/div[1]/div[2]/div[1]/div[9]",
               endOffset:70
            }
         ]
      }
   ]
}

```
*Filter Request*

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/contract/44/annotations?page=1`

Response

HTTP Status Code 200

```
{  
   total:1,
   result:[  
      {  
         contract_id:44,
         id:"33",
         quote:"Petroleum",
         text:"petroleum",
         tags:[  
            "Local-Company-Name",
            "Company-structure"
         ],
         category:"Legal Enterprise Identifier",
         page_no:1,
         ranges:[  
            {  
               start:"/div[1]/div[2]/div[1]/div[1]",
               startOffset:0,
               end:"/div[1]/div[2]/div[1]/div[1]",
               endOffset:9
            }
         ]
      }
   ]
}

```
