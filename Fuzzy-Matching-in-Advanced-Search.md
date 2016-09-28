###  Fuzzy Logic

Elasticsearch fuzzy matching in fulltext search deals with typos and spelling mistakes.
Fuzzy matching treats two words that are “fuzzily” similar as if they were the same word by substitution, insertion, deletion or transposition of character. Here is the [link](https://www.elastic.co/guide/en/elasticsearch/guide/current/fuzziness.html) for detail explanation.

So it find certain word from pdf_text string and annotation text string indexed in elasticsearch database which are fuzzily similar and match those words.

We have set fuzzy_prefix_length =4 , because maximum spelling mistakes occur in the word length greater than 4 , which means if a word length is less than or equal to 4 then the fuzzy logic is not applied.
By default it fuzzy search is applied unless the query is wrapped . ie "stabilisation"

Examples: 
 * http://rc-site-demo.elasticbeanstalk.com/rc/public/search?q=stabilisation

The possible matching of "stabilisation" is also "_stabilization_" which is found in our pdf text or annotations text. 

So it also display the result for "_stabilization_" .
![withfuzzy](https://cloud.githubusercontent.com/assets/7577697/18911434/c6156820-859c-11e6-918b-95a6ced2de30.png)

113 results are found.

* When stabilisation is searched by wrapping "stabilisation" 

  http://rc-site-demo.elasticbeanstalk.com/rc/public/search?q=%22stabilisation%22

![wraptext](https://cloud.githubusercontent.com/assets/7577697/18911508/2e369db6-859d-11e6-8899-d94f43278c89.png)

78 results are found.


* Similarly, on searching stabilisation it with country=Guinea.

  http://rc-site-demo.elasticbeanstalk.com/rc/public/search?q=stabilisation&country=gn

![withoutwrap](https://cloud.githubusercontent.com/assets/7577697/18911976/a6ffc3c4-859f-11e6-9a73-6b498a6292fd.png)

34 results are found .
 
* On searching "stabilisation" (exact search) with country=Guinea .
  http://rc-site-demo.elasticbeanstalk.com/rc/public/search?q=%22stabilisation%22&country=gn

![countrywrap](https://cloud.githubusercontent.com/assets/7577697/18912278/4bb702d2-85a1-11e6-8658-6a7981da0cbb.png)

31 results are found .







