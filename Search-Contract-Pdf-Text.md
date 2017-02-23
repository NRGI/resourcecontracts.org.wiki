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
      contract_id: Integer,
      open_contracting_id: String,
      type: String,
      text: String
   }],
   total:Integer
}
```

**HTTP GET**

Request

`curl -GET http://end-point-uri/contract/977/searchtext?q=Congo`

Response

HTTP Status Code 200


```
{
   total: 2,
   results: [
         {
            page_no: 27,
            contract_id: 977,
            open_contracting_id: "ocds-591adf-2394038626",
            text: "Impôt sur les Sociétés et la soumettra au Congo avec toute la documentation requise à titre de pièces justificatives de ses obligations en matière d'Impôt sur les Sociétés Afin de permettre",
            type: "text" or "annotation"
         },
         {
            page_no: 22,
            contract_id: 977,
            open_contracting_id: "ocds-591adf-2394038626",
            text: "22 CHAPITRE VI - VERIFICATION DES COMPTES ARTICLE 22 Le Congo peut vérifier la comptabilité des Coûts Pétroliers, soit par ses propres agents, soit par l'intermédiaire",
            type: "text" or "annotation"
         }
   ]

}
```