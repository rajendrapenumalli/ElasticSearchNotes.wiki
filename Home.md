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
  * Elasticsearch is a **full-text searching engine** that stores **schema-free** JSON documents
* DB Type : Document based NoSQL DB
* Basic Concepts Of Elastic Search
* RDBMS Equivalents in Elastic Search 
### Lucene
* Is an open-source Java full-text search library which makes it easy to add search functionality to an application or website
* Lucene is a library written in Java
* Lucene library has methods written in Java which are optimized for different search strategies. 
* Lucene is the most popular search library ever created
* Reference: https://github.com/jmaciasluque/hello-lucene/blob/master/src/main/java/me/juanmacias/HelloLucene.java

### Elastic Search Installation(Docker Way)
* docker pull docker.elastic.co/elasticsearch/elasticsearch:7.6.2
* docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.6.2

#### Base URL
* http://localhost:9200

| S.No | ES | RDBMS |    
| --- | --- | --- |
| 1 | Cluster | Database |
| 2 | Shard | Shard |
| 3 | Type Mapping | Table Schema |
| 4 | Index | Table |
| 5 | Field | Column |
| 6 | Document | Row |

![indexing-and-searching](https://github.com/rajendrapenumalli/ElasticSearchNotes/blob/master/indexing-and-searching.jpg)
### Another way of analogy
* MySQL => Databases => Tables => Rows/Columns
* ElasticSearch => Indices => Types => Documents with Properties

####  Elastic Internal Organization
*  Create Index
*  Mapping Type   : Mapping is nothing but the schema for the documents in Elasticsearch
*  Create Document
*  Read Document

![Elastic_Search_Internal_org](https://github.com/rajendrapenumalli/ElasticSearchNotes/blob/master/Elastic_Search_Internal_org.png)


### REST API:
##### Every feature of Elasticsearch is exposed as a REST API which is accessed by JSON over HTTP:
*  **Index API**: Used to document the index.
*  **Get API**: Used to retrieve the document.
*  **Search API**: Used to submit your query and get a result.
*  **Put Mapping API**: Used to override default choices and define the mapping.
* Restful APIs are used to interact with ElasticSearch
* To get a list of all available indices in your elasticsearch, 
  * use the following URL :
http://localhost:9200/_cat/indices
* The generic pattern used to make a RESTful call is as shown below:
* **REST API Format** : http://host:port/[index]/[type]/[_action/id]
* Example: 
  * http://localhost:9200/company/employee/_search
  * http://localhost:9200/company/employee/_search
  * http://localhost:9200/vehicles/car/_search
  * http://localhost:9200/vehicles/bike/_search
  * http://localhost:9200/vehicles/truck/_search
#### Operations that We can perform on Elasticsearch
*  Create an index
*  Create a document
*  Read a document
*  Update a document
*  Delete a document


### Query DSL
* Query-DSL is a JSON interface provided by Elasticsearch to write queries in the JSON format.
* Allows to write any query that one may write in Lucene.
##### Syntax:
* Query-DSL syntax:
```
{
"query": {},
"from": 0,
"size": 20,
"_source": ["field1","field2"]
}
```

### Algorithems
Tf–idf or TFIDF, short for term frequency–inverse document frequency

### References:
* https://gist.github.com/ruanbekker/e8a09604b14f37e8d2f743a87b930f93#ingest-documents-into-elasticsearch
* https://medium.com/@2arunpmohan 
* https://dzone.com/articles/23-useful-elasticsearch-example-queries
* https://medium.com/@ashish_fagna/getting-started-with-elasticsearch-creating-indices-inserting-values-and-retrieving-data-e3122e9b12c6
* https://dzone.com/articles/elastic-search-advantages-case-studies-amp-books
