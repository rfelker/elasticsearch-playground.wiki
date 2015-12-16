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
While you can do a fuzzy full text search with the query DSL (and really much more, we will see this later) you can do more precise filtering with the filter DSL. See the following examples based on the *person* `_index` and document `_type` *data*:  

```json
GET /person/data/_search
{
    "filter": {
        "term": {
           "gender": "female"
        }
    }
}
```

This filter finds all women: The field `gender` must have an exact value of *female*. One of the results looks like the following example and show you the document structure:

```json
{
   "_index": "person",
   "_type": "data",
   "_id": "19",
   "_score": 1,
   "_source": {
      "birthday": "1948-06-04",
      "firstname": "Ladonna",
      "address": {
         "city": "Brule",
         "street": "15 Dahill Road",
         "latitude": -60.185741,
         "state": "Wisconsin",
         "longitude": -12.188924
      },
      "gender": "female",
      "phone": "+1 (816) 428-3029",
      "surname": "Whitney",
      "company": "Exoblue",
      "comment": "Ladonna is 67 years old and lives in Wisconsin, has 2 children and a great hobby called baseball",
      "email": "ladonnawhitney@exoblue.com",
      "hobby": "baseball"
   }
}
```


```json
GET /person/data/_search
{
   "filter": {
      "range": {
         "birthday": {
             "gte" : "1970-01-01",
             "lte" : "1970-01-31"
         }
      }
   }
}
```

Find all persons which were born in January of 1970: The `birthday` field must be in a `range` between the 1st and the 31st of January 1970.

```json
GET /person/data/_search
{
   "filter": {
      "bool": {
         "must": [
            {"term": {"gender": "male"}},
            {"range": {"address.longitude": {"gte": "20", "lte": "40"}}}
         ],
         "should": [
            {"range": {"birthday": {"gte": "1970-01-01", "lte": "1970-01-31"}}},
            {"range": {"birthday": {"gte": "1970-12-01", "lte": "1970-12-31"}}}
         ]
      }
   }
}
```

All men who lives in a longitude between 20 and 40 and were born in January or December of 1970. `must` is like AND, `should` means OR and `must_not`means NOT.


##Combining Queries and Filters
Sometimes you need a combination of both: Using a filter in a query or vice versa.

The following shows an example of a filter in a query. The result is all women who lives in an avenue.

```json
GET /person/data/_search
{
    "query": {
        "filtered": {
           "query": {"match": { "address.street": "Avenue"}},
           "filter": {"term": {"gender": "female"}}
        }        
    }
}
```

Because it is much seldom to use a query in a filter (and because I found no example within my test data :-) ) I will not show you an example. See the [Elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/guide/current/_combining_queries_with_filters.html) for further details.

##The _all field
Every document has a special `_all` field which contains the string representation of every field of a document concatenated together and separated by a space. It's not possible to retrieve this field in a response but it can be searched. 

```json
GET /person/data/_search
{
    "query": {
        "match": {
           "_all": "84 female"
        }
    }
}
```

Looks like that the result contains only 84 years old women but it doesn't. Remember that every field is involved in the `_all` field also fields like the phone number or the street where a 84 can also occur.

By default, the `_all` field is enabled for every document. Because it requires more CPU and disk space it can be disabled on a field basis or at all. 

##Validating queries
It's possible to check if a query is valid and get an explanation in a case of an invalid query:

```json
GET /person/data/_validate/query?explain
{
   "query": {
      "match": {
         "address.latitude": "zero"
      }
   }
}
```

The response is:

```json
{
   "valid": false,
   "_shards": {
      "total": 1,
      "successful": 1,
      "failed": 0
   },
   "explanations": [
      {
         "index": "person",
         "valid": false,
         "error": "[person] QueryParsingException[Failed to parse]; nested: NumberFormatException[For input string: \"zero\"];; java.lang.NumberFormatException: For input string: \"zero\""
      }
   ]
}
```

The field `latitude` is of type double and it's not possible to convert the string *zero* to a double.

If you add the additional parameter `&format=yaml` to the query the output will be generated in YAML format which is sometimes a little bit more readable than JSON:

```yaml
---
valid: false
_shards:
  total: 1
  successful: 1
  failed: 0
explanations:
- index: "person"
  valid: false
  error: "[person] QueryParsingException[Failed to parse]; nested: NumberFormatException[For\
    \ input string: \"zero\"];; java.lang.NumberFormatException: For input string:\
    \ \"zero\""

```






 