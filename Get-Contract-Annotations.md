It gives all the annotations for the given contract, there is a page filter option to filter the annotations for the given page only. 

**Resource URI**

`/contract/{id}/annotations?page={page_no}`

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
      id: String
      quote: String,
      text: String,
      tags: Array,
      category: String,
      category_key: String,
      article_reference: String,
      cluster: String,
      page_no: Integer,
      open_contracting_id: String,
      annotation_id: Integer,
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
      id: String,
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
      open_contracting_id: "ocds-591adf-9547768832",
      id: "4418",
      annotation_id: 16118,
      quote: null,
      text: "Peru",
      category: "Country",
      category_key: "year-of-contract-signature",
      article_reference: "",
      page_no: 1,
      cluster: "General",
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
      open_contracting_id: "ocds-591adf-9547768832",
      id: "810",
      annotation_id: 16116,
      quote: null,
      text: "Peru",
      category: "Country",
      category_key: "country",
      article_reference: "",
      page_no: 1,
      cluster: "General",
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
   }]
}

```
*Filter Request*

`curl -GET http://end-point-uri/contract/999/annotations?page=1`

Response

HTTP Status Code 200

```
{
   total: 1,
   result: [
   {
     contract_id: 999,
     open_contracting_id: "ocds-591adf-9547768832",
     id: "6160",
     annotation_id: 16118,
     quote: null,
     text: "2013",
     category: "Year of contract signature",
     category_key: "year-of-contract-signature",
     article_reference: "",
     page_no: 1,
     cluster: "General",
     shapes: [
     {
        type: "rect",
        geometry: {
           x: 0.37285714285714,
           width: 0.06,
           y: 0.59210213776722,
           height: 0.032114014251782
        }
    }]
   }]
}

```