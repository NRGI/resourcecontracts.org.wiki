It gives all the contracts in the system with the basic metadata. The purpose is to do the listing of the contracts. It will allow basic optional filters for different sub-sites like for OLC,RC or for specific country. The filter will be limited to country code, year and category (OLC or RC). 


**Resource URI**

`/contracts?country_code={country_code}&year={year}&resource={resource}&category={category}&sort_by={sort_by}&order={order}&per_page={per_page}&from={from}`

|Parameter|Description   |
|---|---|
|country_code| Filters the search result by country i.e country_code=cd. (Optional)|
|year| Filters the search result by year  i.e year=2005 (Optional)|
|category| It filters the search result by the category. We have two options for this a)rc b) olc. i.e category=rc / olc. |
|resource| Filters the search result by resource i.e resource=coal. The parameter to be passed is case sensitive Eg. contracts?resource=Gold  (Optional). |
|sort_by|It sorts the result according to contract name , contract type , resource , country and year.(Optional) Eg. contracts?resource=Gold&&sort_by=country,contract_name,resource |
|order|It orders the result in asc(ascending) or desc(descending).Default is asc(ascending).(optional). Eg. contracts?sort_by=country&&order=asc |
|per_page|It limit the search.Default is 25. Eg. contracts?sort_by=country&per_page=10 |
|from|Offset of next page result.Default is 0. Eg. contracts?sort_by=country&per_page=10&from=20 |

**Response Attributes**

```
{  
   "total":Integer,
   "per_page":Integer,
   "from":Integer,
   "results":[  
      {  
         "id":Integer,
         "open_contracting_id":String,
         "name":String,
         "country_code":String,
         "year_signed":Integer,
         "date_signed":String,
         "contract_type":Array,
         "language":String,
         "resource":Array,
         "category": Array (RC or OLC),
         "is_ocr_reviewed":Boolean
      }
   ]
}
```

**HTTP GET**

*Default Request*


`curl -GET http://end-point-uri/contracts`

Response

HTTP Status Code 200

```
{
	total: 2,
	per_page: 25,
	from: 0,
	results: [
				{
					contract_id: 1,
					contract_name: "Iraqi Kurdistan Akri-Bijeel-Block Kalegran LTD PSC",
					country: "Iraq",
					country_code: "IQ",
					signature_date: "2007-11-06",
					contract_type: "Production or Profit Sharing Agreement",
					language: "en",
					resources: [
					"Hydrocarbons"
					],
					file_size: 10871673,
					category: [
					"rc"
					]
				},
				{
					contract_id: 2,
					contract_name: "Group ZETAH, Procedure Comptable - Congo-Brazzaville, 1996",
					country: "Congo",
					country_code: "CG",
					signature_date: null,
					contract_type: "Production Sharing Contract",
					language: "en",
					resources: [
					"Hydrocarbons"
					],
					file_size: 8836254,
					category: [
					"rc"
					]
				}
			]
}				


```

*Parameterized Request*

Response

HTTP Status Code 200

 `curl -XGET http://end-point-uri/contracts?year=2005&country_code=lr&resource=Gold&per_page=5&from=0&sort_by=country&order=desc`


```
{
	total: 2,
	per_page: 5,
	from: "0",
	results: [
	{
			contract_id: 866,
			contract_name: "Golden Ventures - Liberia, 2005",
			country: "Liberia",
			country_code: "LR",
			signature_date: "2007-02-10",
			contract_type: "Exploration Permit/License",
			language: "en",
			resources: [
			"Gold",
			"Diamonds",
			"Other minerals"
			],
			file_size: 1774472,
			category: [
			"rc"
			]
	},
	{
			contract_id: 874,
			contract_name: "Deveton Mining - Liberia, 2005",
			country: "Liberia",
			country_code: "LR",
			signature_date: "2006-10-09",
			contract_type: "Exploration Permit/License",
			language: "en",
			resources: [
			"Gold",
			"Diamonds"
			],
			file_size: 1428997,
			category: [
			"rc"
			]
	}
}
```