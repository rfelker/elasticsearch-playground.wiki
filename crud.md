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
    "name" : "James P. Sullivan",
    "summary" : "Sulley is a top scarer under his boss Henry J. Waternoose, III, who is the CEO of Monsters, Inc. Sulley's best friend and sidekick is Mike Wazowski. His mother is Mrs. Sullivan (who is not seen in the movie, but mentioned by Mike) and his dad is the famous scarer Bill Sullivan. When he is first seen, Sulley is the top scarer at Monsters, Inc., responsible for generating the majority of scares that provide power for the city of Monstropolis."    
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

... and Elasticsearch will responds with:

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











