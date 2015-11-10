## Info

Elasticsearch Endpoint: If you are using ES locally, it will be localhost:9200

Current Index: rc_nrgi2

Document Types: 

* metadata
* annotations
* pdf_text

## Usage 

**Get the document by id**

The get API allows to get a typed JSON document from the index based on its id.  

Usage:

`curl -XGET 'localhost:9200/{index_name}/{type_name}/{id}'`

Example:

`curl -XGET localhost:9200/rc_nrgi/metadata/1`

`curl -XGET localhost:9200/rc_nrgi/pdf_text/1`

`curl -XGET localhost:9200/rc_nrgi/annotations/1`

**Search** 

The search API allows to execute a search query and get back search hits that match the query.

Usage:

`curl -XGET localhost:9200/{index_name}/{type_name}/_search?q={search_text}`

Example: 

`curl -XGET localhost:9200/rc_nrgi/metadata/_search?q=mining`

=> gets all the metadata document of matched search text.

`curl -XGET localhost:9200/rc_nrgi/metadata/_search?q=metadata.contract_name:mining`

=> gets all the document of metadata where metadata.contract_name has 'mining' text.

**Query**

Example:
   
`curl 'localhost:9200/rc_nrgi/metadata/_search?pretty' -d '{"query":{"term":{"metadata.country.code":"dz"}}}'`

=> gets all the metadata of specific country
      
`curl 'localhost:9200/rc_nrgi/pdf_text/_search?pretty' -d '{"query":{"term":{"contract_id":679}}}'`

=> gets all the pdf text of specific contract_id


For more information go to [Elasticsearch documentation](https://www.elastic.co/) .
