### Welcome to the Elastic Search Notes wiki!
![ES.png](https://github.com/rajendrapenumalli/ElasticSearchNotes/blob/master/ES.png)
* Introduction
  * Elasticsearch (ES) is one such NoSQL distributed database.
  * Search engine build on top of **Lucene**.
  * If data is huge then RDBMS will work slowly 
  * NoSQL is the alternative to have low response time and high performance.
  * Elasticsearch is a near-real-time search platform.
  * The index is a collection of documents that have similar characteristics.
    * Eg:
      * Customer data
      * Product information
  * Elasticsearch uses document definitions that act as tables.
  * **Capable full text search solution**  
* DB Type : Document based NoSQL DB
* Basic Concepts Of Elastic Search
* RDBMS Equivalents in Elastic Search 
### Lucene
* Is an open-source Java full-text search library which makes it easy to add search functionality to an application or website
* Lucene is a library written in Java
* Lucene library has methods written in Java which are optimized for different search strategies. 
* Lucene is the most popular search library ever created
* Reference: https://github.com/jmaciasluque/hello-lucene/blob/master/src/main/java/me/juanmacias/HelloLucene.java
#### Base URL
* http://localhost:9200

| S.No | ES | RDBMS |    
| --- | --- | --- |
| 1 | Cluster | Database |
| 2 | Shard | Shard |
| 3 | Mapping | Table Schema |
| 4 | Index | Table |
| 5 | Field | Column |
| 6 | Document | Row |

#### Every feature of Elasticsearch is exposed as a REST API which is accessed by JSON over HTTP:
*  **Index API**: Used to document the index.
*  **Get API**: Used to retrieve the document.
*  **Search API**: Used to submit your query and get a result.
*  **Put Mapping API**: Used to override default choices and define the mapping.




### References:
https://dzone.com/articles/23-useful-elasticsearch-example-queries