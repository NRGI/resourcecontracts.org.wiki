It provide the result of full text search on metadata,text and annotations.

**Resource URI**

`/contracts/fulltextsearch?q={search_text}&country={country_code}&year={year},&type={type}&sort_by={sort_by}&order={order}&per_page={per_page}&from={from}`

|Parameter|Description   |
|---|---|
|search_text   |String text that used to search. |
|country|It is use to filter the search result by country which can be multiple and is separated by comma  i.e country=NP,US. (Optional)|
|year|It filter the search result by year which can be multiple and is separated by comma i.e year=2010,2011. (Optional)|
|type|It searches in metadata,pdf-text or annotations.(Optional) |
|sort_by|It sorts the result according to country or year.(Optional)|
|order|It order the result in ascending or descending.(optional) |
|per_page|It limit the search.Default is 1000.|
|from|Offset of next page result.|
