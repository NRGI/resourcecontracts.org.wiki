It gives all the annotations for the given contract, there is a page filter option to filter the annotations for the given page only. 

**Resource URI**

`contract/{id}/annotations?page={page_no}`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |A integer that uniquely identifies this Contract.   |
|page_no| Optional page number |

Response Attribute

```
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

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/32/annotations`

Response

HTTP Status Code 200

```
{  
    Need to update this. 
}

Need another example using page filter.