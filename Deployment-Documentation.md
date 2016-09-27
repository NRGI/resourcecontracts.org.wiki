The deployment guides are maintained in each repository of the components.

The main RC system 
https://github.com/NRGI/resourcecontracts.org/blob/master/readme.md

We are using Amazon Elasticsearch service to index the contracts.

The following API reads the data from Elasticsearch
https://github.com/younginnovations/resourcecontracts-api/blob/master/readme.md

The subsite reads the data from the API, maintained here.
https://github.com/younginnovations/resourcecontracts-rc-subsite

Country subsite deployment will be covered once the code is restructured for country site. Currently both RC/OLC and country sites are maintained in different git branches. The codes need to be streamlined. 