### What is first

* [Secondary Derivative Datasets](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets)

### What we will cover


### Let's get to it

* Grab the full dump
    * https://github.com/timrdf/csv2rdf4lod-automation/wiki/One-click-data-dump
    * [source/us/dataset/cr-full-dump/version/latest](http://opendap.tw.rpi.edu/source/us/dataset/cr-full-dump/version/latest)'s void:dataDump is 
[source/us/file/cr-full-dump/version/latest/conversion/us-cr-full-dump-latest.ttl.gz](http://opendap.tw.rpi.edu/source/us/file/cr-full-dump/version/latest/conversion/us-cr-full-dump-latest.ttl.gz)
* get the URI nodes, calculate the domain of it.
* hash the domain, if file not exists, whois it into source/
* grep it for a quick triple into automatic/
* aggregate it.

### What is next