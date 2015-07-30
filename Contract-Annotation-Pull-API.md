It provide all the annotations of contract text.

**Resource URI**
`/contracts/{id}/annotations`

**Resource Properties**

|Property|Description   |
|---|---|
|id   |A 34 character string that uniquely identifies this Annotations.   |

Response Attribute

```
[  
   {  
      quote: String,
      text: String,
      tag: Array,
      page_no: Integer,
      ranges:{  
         endOffset: Integer,
         start: String,
         end: String,
         startOffset:Integer
      }
   },
]
```

**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/32/annotations`

Response

```
[  
   {  
      quote:"Rio Tinto International Holdings Limited",
      text:"Company",
      tag:[  
         "Local-Company-Name",
         "holdings",
         "limited"
      ],
      page_no:2,
      ranges:{  
         endOffset:41,
         start:"/div[1]/div[2]/div[1]/div[14]",
         end:"/div[1]/div[2]/div[1]/div[14]",
         startOffset:1
      }
   },
   {  
      quote:"MONGOLIA",
      text:"country",
      tag:[  

      ],
      page_no:1,
      ranges:{  
         start:"/div[1]/div[2]/div[1]/div[4]",
         startOffset:19,
         end:"/div[1]/div[2]/div[1]/div[4]",
         endOffset:27
      }
   },
   {  
      quote:"October 2009",
      text:"",
      tag:[  
         "2009",
         "date"
      ],
      page_no:2,
      ranges:{  
         endOffset:65,
         start:"/div[1]/div[2]/div[1]/div[15]",
         end:"/div[1]/div[2]/div[1]/div[15]",
         startOffset:53
      }
   },
   {  
      quote:"respectively",
      text:"xxxx",
      tag:[  

      ],
      page_no:2,
      ranges:{  
         start:"/div[1]/div[2]/div[1]/div[4]",
         startOffset:20,
         end:"/div[1]/div[2]/div[1]/div[4]",
         endOffset:32
      }
   },
   {  
      quote:"INTERNATIONAL",
      text:"International",
      tag:[  
         "Local-Company-Name"
      ],
      page_no:1,
      ranges:{  
         endOffset:24,
         start:"/div[1]/div[2]/div[1]/div[10]",
         end:"/div[1]/div[2]/div[1]/div[10]",
         startOffset:11
      }
   }
]