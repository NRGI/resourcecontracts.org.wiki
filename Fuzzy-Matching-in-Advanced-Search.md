###  Fuzzy Logic

Elasticsearch fuzzy matching in fulltext search deals with typos and spelling mistakes.
Fuzzy matching treats two words that are “fuzzily” similar as if they were the same word by substitution, insertion, deletion or transposition of character. Here is the [link](https://www.elastic.co/guide/en/elasticsearch/guide/current/fuzziness.html) for detail explanation.

So it find certain word from pdf_text indexed in elasticsearch database which are fuzzily similar and match those words.

We have set fuzzy_prefix_length = 4  cause maximum spelling mistakes occur in the word length greater than 4 , which means if a word length is less than or equal to 4 then the fuzzy logic is not applied.


Examples: 
 http://rc-site-demo.elasticbeanstalk.com/rc/public/search?q=stabilisation

The possible matching of "stabilisation" is also "_stabilization_" which is found in our pdf text or annotations text. 

![alsoshowing](https://cloud.githubusercontent.com/assets/7577697/18775075/f40e2888-817e-11e6-85db-a8eaefadd82d.png)

So it also display the result for "_stabilization_" .

![searchresult](https://cloud.githubusercontent.com/assets/7577697/18775200/da643958-817f-11e6-8c35-908804132a5e.png)



