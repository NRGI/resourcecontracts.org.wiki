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
      category: String,
      category_key: String,
      article_reference: String,
      cluster: String,
      page_no: Integer,
      open_contracting_id: String,
      annotation_id: Integer,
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

`curl -GET http://end-point-uri/contract/999/annotations`

Response

HTTP Status Code 200

```
{
   total: 2,
   result: [
      {
      contract_id: 999,
      id: "4418",
      quote: null,
      text: "Peru",
      tags: [ ],
      category: "Country",
      page_no: 1,
      shapes: [
         {
            type: "rect",
            geometry: {
                  x: 0.59428571428571,
                  width: 0.054285714285714,
                  y: 0.16057007125891,
                  height: 0.030106888361045
                     }
         }
            ]
      },
       {
      contract_id: 999,
      id: "4420",
      quote: null,
      text: "2013",
      tags: [ ],
      category: "Year of contract signature",
      page_no: 1,
      shapes: [
         {
            type: "rect",
            geometry: {
                  x: 0.59428571428571,
                  width: 0.054285714285714,
                  y: 0.16057007125891,
                  height: 0.030106888361045
                     }
         }
            ]
      }

      ]
}

```
*Filter Request*

`curl -GET http://end-point-uri/contract/999/annotations?page=1`

Response

HTTP Status Code 200

```
{
   total: 2,
   result: [
      {
      contract_id: 999,
      id: "4418",
      quote: null,
      text: "Peru",
      tags: [ ],
      category: "Country",
      page_no: 1,
      shapes: [
         {
            type: "rect",
            geometry: {
                  x: 0.59428571428571,
                  width: 0.054285714285714,
                  y: 0.16057007125891,
                  height: 0.030106888361045
                     }
         }
            ]
      }
  ]
}

```