### What is first

* [Secondary Derivative Datasets](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets)

### What we will cover

This page describes a [Secondary Derivative Datasets](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets#wiki-implementing-a-derived-dataset) that collects the [whois](http://en.wikipedia.org/wiki/Whois) for every domain that appears in our own Prizms node. This was inspired by Hartig's [Provenance Information in the Web of Data
](http://ceur-ws.org/Vol-538/ldow2009_paper18.pdf) at LDOW 2009.

### Let's get to it

Pseudo-code of [actual implementation](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-whois-domain.sh#L170):

* Grab the full dump
    * https://github.com/timrdf/csv2rdf4lod-automation/wiki/One-click-data-dump
    * [source/us/dataset/cr-full-dump/version/latest](http://opendap.tw.rpi.edu/source/us/dataset/cr-full-dump/version/latest)'s void:dataDump is 
[source/us/file/cr-full-dump/version/latest/conversion/us-cr-full-dump-latest.ttl.gz](http://opendap.tw.rpi.edu/source/us/file/cr-full-dump/version/latest/conversion/us-cr-full-dump-latest.ttl.gz)
* get the URI nodes, calculate the domain of it.
* hash the domain, if file not exists, whois it into source/
* grep it for a quick triple into automatic/
* aggregate it.

Results in:

```
$ head manual/domains.csv 
http://purl.org/twc/vocab/conversion/AggregateDataset
http://alvaro.graves.cl
http://data.lod2.eu/2011/tools/CSV2RDF4LOD
http://datahub.io/dataset/dbpedia
http://datahub.io/dataset/twc-opendap

$ cat manual/domain-datahub.io
datahub.io

$ cat source/datahub.io.txt 
Domain : datahub.io
Status : Live
Expiry : 2014-12-01

NS 1   : ns10.dnsmadeeasy.com
NS 2   : ns11.dnsmadeeasy.com
NS 3   : ns12.dnsmadeeasy.com
NS 4   : ns13.dnsmadeeasy.com
NS 5   : ns14.dnsmadeeasy.com

Owner  : Rufus Pollock
Owner  : Open Knowledge Foundation
Owner  : St John's Innovation Centre
Owner  : Cambridge
Owner  : .
Owner  : GB
```

Punting, due to issues:

* Need to sleep between `whois` requests; they clam up quickly to avoid spamming.
* Some issues on `.uk` domains. 
* The responses are irregular and will be difficult to parse fully.
* Extensive usage restrictions

Handling PLDs:

* a list from mozilla of top level domains: https://mxr.mozilla.org/mozilla-central/source/netwerk/dns/effective_tld_names.dat?raw=1
* LDSpider has [getPLD(URI url)](https://code.google.com/p/ldspider/source/browse/trunk/src/main/java/com/ontologycentral/ldspider/tld/TldManager.java#73)
* Explosion of gTLD in 2014: http://todlock.com/introduction-to-the-new-gtlds-generic-top-level-domain-names/

### What is next