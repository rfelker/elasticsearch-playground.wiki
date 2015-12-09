# CRUD
First we will use the sample data from the previously stated GitHub repository.
## Create an index
If you haven't done it before, create the *comicbook* index with the following command:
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

Windows users can download cURL ([here](http://curl.haxx.se/download.html)) or use Sense for Chrome.
