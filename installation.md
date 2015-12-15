# Installation
## Elasticsearch
Download Elasticsearch from [www.elastic.co] (https://www.elastic.co/downloads/elasticsearch) and follow the installation steps.

Start elasticsearch by running *./bin/ealsticsearch* on Unix or *bin/ealsitcsearch.bat* on Windows machines.

## Sample Data
To play around with Elasticsearch you need some data. A good starting point is the data from [this GitHub repository] (https://github.com/royrusso/elasticsearch-sample-index). After following the instructions and importing the documents in Elasticsearch you will have an index *comicbook* with a document type *superhero* and roughly 150 superheros with a *name* and a *summary* to search for.

This repository also contains generated sample data with 10.000 data sets for importing into Elasticsearch. Look at the [first page of the repository](https://github.com/rfelker/elasticsearch-playground) for instructions about how to import the test data.

The following examples are based on both data sets. If you like to play around with these examples you should import both.

### More Data
If this is not enough data you can download free ebooks from [Project Gutenberg](https://www.gutenberg.org/), movie data from the [Internet Movie Database](http://www.imdb.com/interfaces) or even more data from a [data dump from StackExchange](https://archive.org/details/stackexchange).
