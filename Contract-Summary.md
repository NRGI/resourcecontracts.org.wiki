**What is a contract summary**

A contract summary provides is brief text which has been drafted by researchers contributing to the ResourceContracts site 

**Resource URI**

`/contracts/summary`

**Response Attribute**



```
{  
   country_summary:[  
      {  
         key:"as",
         doc_count:1
      }
      
   ],
   year_summary:[  
      {  
         key:"2015",
         doc_count:1
      }
     
   ],
   resource_summary:[  
      {  
         key:"base",
         doc_count:1
      }
      
   ],
   contract_count:1
}
```


**HTTP GET**

Request

`curl -GET http://rc-site-demo.elasticbeanstalk.com/api/es/contracts/summary`

Response

HTTP Status Code 200


```
{  
   country_summary:[  
      {  
         key:String,
         doc_count:Integer
      }
      
   ],
   year_summary:[  
      {  
         key:String,
         doc_count:Integer
      }
     
   ],
   resource_summary:[  
      {  
         key:String,
         doc_count:Integer
      }
      
   ],
   contract_count:Integer
}