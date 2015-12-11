#Searching documents
The simplest search in Elasticseach which can be executed is

```json
GET _search
```


The response looks like this:

```json

{
   "took": 48,
   "timed_out": false,
   "_shards": {
      "total": 16,
      "successful": 16,
      "failed": 0
   },
   "hits": {
      "total": 158,
      "max_score": 1,
      "hits": [
         {
            "_index": "comicbook",
            "_type": "superhero",
            "_id": "2",
            "_score": 1,
            "_source": {
               "name": "Spider-Man",
               "summary": "Spider-Man is ..."
            }
         },
         {
            "_index": "comicbook",
            "_type": "superhero",
            "_id": "4",
            "_score": 1,
            "_source": {
               "name": "Wolverine",
               "summary": "Wolverine is ..."
            }
         },

... up to 10 results ...

         {
            "_index": "fantasybook",
            "_type": "wizard",
            "_id": "1",
            "_score": 1,
            "_source": {
               "name": " Gandalf",
               "summary": "Gandalf is ..."
            }    
         }
      ]
   }
}
```
 
The field `total` is the number of documents that matched our query and the field `hits` contains the first 10 documents. The `took` field tells us that the request took 48 ms to execute. Because the query has no parameters we got documents from every `_index` and document `_type` from Elasticsearch.

Assume we have an additional `_index` *fantasybook* with a document `_type` *wizard* then you can execute search queries like: 

```json
GET /comicbook/_search
GET /comicbook/superhero/_search
GET /comicbook,fantasybook/_search
GET /com*,fan*/_search
GET /comicbook,fantasybook/superhero,wizard/_search
GET /_all/superhero,wizard/_search
```
##Pagination
In our last example we got only the first ten documents out of 158. But how can we get more? The solution is *pagination*. With the following three requests we will get the first three pages:

```json
GET /comicbook/superhero/_search?size=10&from=0
GET /comicbook/superhero/_search?size=10&from=10
GET /comicbook/superhero/_search?size=10&from=20
```

The parameter `size` is the (max.) number of possible results in a request and the parameter `from` the starting point (the number of skipped results). The equivalent in SQL to the last request is `SELECT * FROM table LIMIT 10 OFFSET 20`.

> A little warning about pagination: The deeper we dive into the pages the more expensive are the requests. See [Deep Paging in Distributed Systems](https://www.elastic.co/guide/en/elasticsearch/guide/current/pagination.html)

##Query DSL
The last search examples are all very simple and restricted in their functionality. To define more complex queries Elasticsearch provides a query DSL. The same search like `GET _search` looks in query DSL like this:

```json
GET /_search
{
   "query": {
      "match_all": {}
   }
}
```

Some more examples: 

Search over *all* documents (all indizes and all types) and find the documents with *Spider* in their `name` field: 

```json
GET /_search
{
   "query": {
      "match": {
         "name": "Spider"
      }
   }
}
```

> Yes, you see a `GET` method with a body. The HTTP protocol says nothing about if this is allowed or not. You can also use the same request with the `POST` method but the `GET` method describes better what you are doing. Be aware that some HTTP servers doesn't support a `GET` with a body and that's the reason why Elasticsearch support both.

Search over all documents in the *comicbook* `_index` with document `_type` *superhero* and with *Marvel* in the `summary` field but without *Spider-Man*:

```json
GET /comicbook/superhero/_search
{
   "query": {
      "bool": {
         "must": {
            "match": {
               "summary": "Marvel"
            }
         },
         "must_not": {
            "match": {
               "summary": "Spider-Man"
            }
         }
      }
   }
}
```

##Filter DSL
While you can do a fuzzy full text search with the query DSL (and really much more, we will see this later) you can do more precise filtering with the filter DSL.


 