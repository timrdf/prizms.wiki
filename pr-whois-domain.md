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

* Defined by *Hsin-Tsang Lee, Derek Leonard, Xiaoming Wang, and Dmitri Loguinov. [Irlbot: scaling to 6 billion pages and beyond](http://irl.cse.tamu.edu/people/hsin-tsang/papers/www2008.pdf). In WWW ’08: Proceeding of the 17th international conference on World Wide Web, pages 427–436. ACM, 2008.*
* a list from mozilla of top level domains: https://mxr.mozilla.org/mozilla-central/source/netwerk/dns/effective_tld_names.dat?raw=1
* LDSpider has [getPLD(URI url)](https://code.google.com/p/ldspider/source/browse/trunk/src/main/java/com/ontologycentral/ldspider/tld/TldManager.java#73)
* Explosion of gTLD in 2014: http://todlock.com/introduction-to-the-new-gtlds-generic-top-level-domain-names/
* [Graph Structure in the Web –
Aggregated by Pay-Level Domain](http://www.sheridanprinting.com/14-websci4chRV610jmp/docs/p119.pdf)
* Dyldo 2012 [paper](http://events.linkeddata.org/ldow2012/papers/ldow2012-paper-14.pdf) [slides](http://events.linkeddata.org/ldow2012/slides/ldow2012-slides-14.pdf)

```
$ curl -LO http://opendap.tw.rpi.edu/source/us/file/cr-full-dump/version/latest/conversion/us-cr-full-dump-latest.ttl.gz
$ mkdir us-cr-full-dump-latest && cd us-cr-full-dump-latest
$ uri-nodes.sh ../us-cr-full-dump-latest.ttl.gz | java edu.rpi.tw.string.uri.TldManager +@ > counts.csv 2> errors.txt

$ cat counts.csv | sort -u -k 2 -n -r
rpi.edu 1473707
null 97134
nohost 61920
purl.org 33288
w3.org 119
provenanceweb.org 103
openlinksw.com 99
inference-web.org 48
usefulinc.com 25
xmlns.com 18
rdfs.org 17
semanticdesktop.org 11
openprovenance.org 7
data.gov.uk 5
uni-leipzig.org 4
rfc-editor.org 3
ivan-herman.net 2
ietf.org 1

$ wc -l rpi.edu 
 9787118 rpi.edu
```

### What is next

* PLDs are used a lot to evaluate the [Billion Triples Challenge](https://github.com/timrdf/DataFAQs/wiki/Billion-Triples-Challenge) crawls.