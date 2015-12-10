# CRUD
First we will use the sample data from the previously stated GitHub repository.
## Creating an index
If you haven't done it before, create the *comicbook* index with the following command
(Windows users can download cURL [here](http://curl.haxx.se/download.html)):

```bash
curl -XPUT 'http://localhost:9200/comicbook/' -d '{
    "settings" : {
        "index" : {
            "number_of_shards" : 3,
            "number_of_replicas" : 1
        }
    }
}'
```

A simpler way to communicate with Elasticsearch during testing is using the Chrome Plugin [Sense](https://www.elastic.co/blog/found-sense-a-cool-json-aware-interface-to-elasticsearch). After installation you can copy and paste cURL commands directly into the Sense editor and it will automatically transforms the query to its own syntax:

```json
PUT /comicbook/
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3,
            "number_of_replicas" : 1
        }
    }
}
```
From now we will use Sense for playing around with Elasticsearch.

Check the state of the new index with...

```json
GET /comicbook/_settings
``` 

...and Elasticsearch should answer with something like:

```json
{
   "comicbook": {
      "settings": {
         "index": {
            "creation_date": "1449585366909",
            "number_of_shards": "3",
            "number_of_replicas": "1",
            "uuid": "IFNEWGTpTP2AVDVKJYKmAw",
            "version": {
               "created": "2010099"
            }
         }
      }
   }
}
```
#Creating a document
Now we will create our first document. In the context of Elasticsearch, creating a document means *indexing a document and make it searchable*. A document is allways just a JSON object (which may contain other JSON objects) with metadata information stored under a unique ID.

When you execute...

```json
POST /comicbook/superhero/999
{
   "name": "James P. Sullivan",
   "summary": "Sulley is a top scarer under his boss Henry J. Waternoose, III, who is the CEO of Monsters, Inc. Sulley's best friend and sidekick is Mike Wazowski. His mother is Mrs. Sullivan (who is not seen in the movie, but mentioned by Mike) and his dad is the famous scarer Bill Sullivan. When he is first seen, Sulley is the top scarer at Monsters, Inc., responsible for generating the majority of scares that provide power for the city of Monstropolis."
}

```
...then Elasticsearch will response with:

```json
{
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 1,
   "_shards": {
      "total": 2,
      "successful": 1,
      "failed": 0
   },
   "created": true
}
```
Now we have indexed our first document. The response tells us that our document was stored under the `_index` *comicbook*, the document `_type` is *superhero* and the document has the `_id` *999*. These three values uniquely identify the document in Elasticsearch. 

#Reading a document
So if we would like to find our document later, we can request it with...

```json
GET /comicbook/superhero/999
``` 

... and Elasticsearch will responses with:

```json
{
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 1,
   "found": true,
   "_source": {
      "name": "James P. Sullivan",
      "summary": "Sulley is a top scarer under his boss Henry J. Waternoose, III, who is the CEO of Monsters, Inc. Sulley's best friend and sidekick is Mike Wazowski. His mother is Mrs. Sullivan (who is not seen in the movie, but mentioned by Mike) and his dad is the famous scarer Bill Sullivan. When he is first seen, Sulley is the top scarer at Monsters, Inc., responsible for generating the majority of scares that provide power for the city of Monstropolis."
   }
}
```

the `_source` field contains the original JSON document that we indexed (saved) earlier in Elasticsearch.

If you are only interested in a part of a document you can do a request like

```json
GET /comicbook/superhero/999?_source=name
```

and the response looks like:

```json
{
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 1,
   "found": true,
   "_source": {
      "name": "James P. Sullivan"
   }
}
```

You can also request muliple fields in a comma-seperated list of field names:

```json
GET /comicbook/superhero/999?_source=name,summary
```

or request only the entire document without any metadata:

```json
GET /comicbook/superhero/999?_source
```

If you are only interested in whether a document exists or not you can use the `HEAD` method instead of the `GET`method:

```json
HEAD /comicbook/superhero/999
```

At the time of writing this method doesn't work in Sense. So here the corresponding request with cURL:

```bash
curl -i -XHEAD http://localhost:9200/comicbook/superhero/999
```

The response looks like

```
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8
Content-Length: 0
```

or maybe

```
HTTP/1.1 404 Not Found
Content-Type: text/plain; charset=UTF-8
Content-Length: 0
```

##Reading multiple documents
It's also possible to read multiple documents with one request. To get the superheroes with `_id` 1 and 2 you can request them with

```json
GET /comicbook/superhero/_mget
{
   "ids": ["2","1"]
}
```

The previous example is the short form of the API if the `_index` and `_type` of the requested documents are the same. Let's take a look at the long version:

```json
GET _mget
{
   "docs": [
      {
         "_index": "comicbook",
         "_type": "superhero",
         "_id": 1
      },
      {
         "_index": "comicbook",
         "_type": "superhero",
         "_id": 2
      }
   ]
}
```

As you can see you can specify all search parameters for each requested document separately if needed. 


#Updating a document
Documents in Elasticsearch are immutable and cannot be changed. Instead you need to replace it which means in Elasticsearch to *reindex* it:

```json
POST /comicbook/superhero/999
{
   "name": "Mike Wazowski",
   "summary": "Mike Wazowski is a proud and confident monster, partly defined by his friendship with James P. Sullivan, whom he works with as his Scaring Assistant, and drives him through an exercise regimen like a strict coach."
}
```

Here we use the same `_index` *comicbook*, the document `_type` *superhero* and the `_id` 999 like before because these fields uniquely identifies a document in Elasticsearch.

The `_version` number was incremented as you can see in the response:

```json
{
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 2,
   "_shards": {
      "total": 2,
      "successful": 1,
      "failed": 0
   },
   "created": false
}
```

In the last example, we updated the entire document. But how can we do partial updates when a document is immutable in Elasticsearch? It's not possible. We have to retrieve it, make changes and reindex the document.

Or we use the `_update` API and can do the same in one request instead of two:

```json
POST /comicbook/superhero/999/_update
{
   "doc": {
      "gender": "male"
   }
}
```

Under the hood Elasticsearch follows the same steps as described before: Retrieve the document, change it and reindex it. But all this is done in one request.

In our last example, we added a new field to the document...

```json
GET /comicbook/superhero/999

{
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 3,
   "found": true,
   "_source": {
      "name": "Mike Wazowski",
      "summary": "Mike Wazowski is a proud and confident monster, partly defined by his friendship with James P. Sullivan, whom he works with as his Scaring Assistant, and drives him through an exercise regimen like a strict coach.",
      "gender": "male"
   }
}
```

...but we can also update an existing one:

```json
POST /comicbook/superhero/999/_update
{
   "doc": {
      "name": "Michael Glotzkowski"
   }
}
```

and the response looks like 

```json
{
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 4,
   "found": true,
   "_source": {
      "name": "Michael Glotzkowski",
      "summary": "Mike Wazowski is a proud and confident monster, partly defined by his friendship with James P. Sullivan, whom he works with as his Scaring Assistant, and drives him through an exercise regimen like a strict coach.",
      "gender": "male"
   }
}
```

The rules are: Existing fields will be overwritten and new fields will be added, objects will be merged together.

#Deleting a document
Deleting a document is very easy. You can use the `DELETE` method...

```json
DELETE /comicbook/superhero/999

{
   "found": true,
   "_index": "comicbook",
   "_type": "superhero",
   "_id": "999",
   "_version": 5,
   "_shards": {
      "total": 2,
      "successful": 1,
      "failed": 0
   }
}
```





















