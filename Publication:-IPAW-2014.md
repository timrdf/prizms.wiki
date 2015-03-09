This pages provides supplemental details of our [IPAW 2014](http://provenanceweek.dlr.de/ipaw/call-participation/) paper:

* **Walking into the Future with PROV Pingback: An Application to OPeNDAP using Prizms**

([paper pdf](https://github.com/timrdf/prizms/blob/master/doc/papers/lebo2014pingback.pdf?raw=true), [talk slides](https://github.com/tetherless-world/opendap/blob/master/doc/presentations/2014.06.10_lebo_prov-pingback_ipaw.odp))


```

@incollection{lebo2014walking,
	Author = {Lebo, Timothy and West, Patrick and McGuinness, Deborah L.},
	Booktitle = {Provenance and Annotation of Data and Processes},
	Editor = {Ludaescher, Bertram and Plale, Beth},
	Keywords = {Data Integration; Transparency; Provenance Granularity; Derived Abstractions; Provenance of Provenance; Linked Data},
	Publisher = {Springer Berlin Heidelberg},
	Series = {Lecture Notes in Computer Science},
	Title = {Walking into the Future with PROV Pingback: An Application to OPeNDAP using Prizms (in press)},
	Year = {2014}}
```

* The GitHub project for the work described in the paper is at https://github.com/tetherless-world/opendap. 
* Its [wiki](https://github.com/tetherless-world/opendap/wiki) contains a lot of details and working notes, including:
    * [Disneyland use case](https://github.com/tetherless-world/opendap/wiki/Use-case:-Disneyland)
* The data site is hosted at http://opendap.tw.rpi.edu with SPARQL endpoint at http://opendap.tw.rpi.edu/sparql. 
* The data site is listed [on datahub.io](http://datahub.io/dataset/twc-opendap).
    * datahub.io doesn't link to its own [listing history](http://datahub.io/dataset/history/twc-opendap), which shows Prizms' weekly updates about the data site.
    * e.g. two new vocabularies are reported on [Feb 06, 2014](http://datahub.io/revision/fa889b86-f166-4393-aabd-a9006ba22618).

### 2 The State of the Linked PROV Cloud

* lodcloud project's [source/openlinksw-com/lod-cloud-cache-ns-prov](https://github.com/timrdf/lodcloud/tree/master/data/source/openlinksw-com/lod-cloud-cache-ns-prov) will reproduce the term occurrence queries.
    * The analysis itself occupies 2.9GB in a development clone of the [lodcloud project](https://github.com/timrdf/lodcloud), which required some manual intervention. Virtually all of the 2.9GB is the 24 million RDF subject URIs of prov:wasDerivedFrom.
    * The initial portion without materializing the subjects was replicated into [version 2014-Mar-03](http://purl.org/twc/lodcloud/source/openlinksw-com/dataset/lod-cloud-cache-ns-prov/version/2014-Mar-03). It contains the counts.
* [This page](https://github.com/timrdf/DataFAQs/wiki/Use-Case:-Analyzing-the-use-of-provenance-in-LOD-Cloud) lists some live queries into datahub.io for lodcloud datasets.

### 3.1 Prizms’ “SDV” Dataset Organization

* The homepage for [SDV Organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization).

### 3.2 A Concrete Basis: Modeling the Structure of the Host System

Details about this section can be found [on the wiki](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#wiki-analyzing-the-svn-repository).

* Dataset "**S1**" ([URI](http://opendap.tw.rpi.edu/source/opendap-org/dataset/opendap/version/svn))
    * In version control at [source/opendap-org/opendap/version/svn](https://github.com/tetherless-world/opendap/tree/master/data/source/opendap-org/opendap/version/svn)
    * [XSL to transform the SVN XML log](https://github.com/tetherless-world/opendap/blob/master/data/source/opendap-org/opendap/src/grddl.xsl)
    * [Example PROV-O modeling of SVN commits](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance#wiki-an-svn-commit-modeled-as-prov)
    * **UPDATE**: The SVN XML -> PROV-O transformation has since been incorporated into https://github.com/timrdf/pvcs/wiki, where Git and Mercurial are also handled.
* Dataset "**S2**" ([URI](http://opendap.tw.rpi.edu/source/us/dataset/opendap-components/version/2014-Jan-07))
    * In version control at [source/us/opendap-components](https://github.com/tetherless-world/opendap/tree/master/data/source/us/opendap-components)
    * [Access metadata](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-components/access.ttl#L20) to the Google Spreadsheet.
    * [Transformation parameters](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-components/version/opendap-components.csv.e1.params.ttl#L79) to convert the spreadsheet into RDF.
* Dataset "**S3**" ([URI](http://opendap.tw.rpi.edu/source/us/dataset/opendap-svn-file-hierarchy/version/2014-Jan-20))
    * In version control at [source/us/opendap-svn-file-hierarchy](https://github.com/tetherless-world/opendap/tree/master/data/source/us/opendap-svn-file-hierarchy)
    * [SPARQL query](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-svn-file-hierarchy/src/svn-files.rq) to find SVN file paths.
    * [Between The Edges](https://github.com/timrdf/DataFAQs/wiki/BTE-Between-The-Edges) was used to analyze the SVN file paths.

### 3.4 Prizms Publishes Host System’s prov:has provenance Target

* The custom [publishing trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers#wiki-4-publication-triggers) to publish the host system's provenance records is at [source/us/opendap-prov/version/publish.sh](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-prov/version/publish.sh).
    * The placement of this script should align with the host system's configuration parameters [cr_data_root](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-PROV-Module#wiki-data-root), [cr_source_id](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-PROV-Module#wiki-provenance-records-sdv-source-identifier), and [cr_dataset_id](https://github.com/tetherless-world/opendap/wiki/OPeNDAP-PROV-Module#wiki-provenance-records-sdv-dataset-identifier).

### 3.5 Prizms Accepts Pingback Pointers

* The implementation for http://opendap.tw.rpi.edu/prov-pingback (<-- intentionally not up) is at [prov-pingback.py](https://github.com/timrdf/prizms/blob/master/src/python/prov-pingback.py).
    * Its domain white list is [here](https://github.com/timrdf/prizms/blob/master/src/python/prov-pingback.py#L11).

(git proxy to track who accesses the repositories, e.g. http://gitprov.org/clone/https/github/provbench/ProvenanceCaptureDisparaties) would behave exactly like https://github.com/provbench/Wikipedia-PROV, but would record that it was cloned and by whom (e.g. IP).

### 3.6 Prizms Retrieves, Analyzes, and Rehosts Pingback Pointers

* The custom [retrieval trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers#wiki-1-retrieval-triggers) that filters away pingbacks is a softlink pointing to [pr-aggregate-pingbacks.sh](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-aggregate-pingbacks.sh).
    * It deletes the retrieval if it's not RDF [here](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-aggregate-pingbacks.sh#L85).
    * It publishes the retrieval ONLY if it contains PROV [here](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-aggregate-pingbacks.sh#L92).

This [SPARQL query](http://bit.ly/lebo-ipaw-paper-query) is the one used to provide the downstream listing shown in the paper.

### 4 Discussion

#### Pingback on Twitter (PB)

(thanks to the reviewer for the suggestion to consider Twitter as a medium for pingbacks).

Twitter's [retweet](https://support.twitter.com/articles/20169873-retweeting-another-person-s-tweet) format is `RT @<cited-user-name> <quotation>`. It would be cool to invent the pingback convention that would be something like:

```
PB @<cited-user-name>+ <cited-users-upstream-antecedent-URL> <downstream-derivation-URL>
```

Examples:
* [A fix to software in response to a tweet about its use](https://twitter.com/timrdf/status/473798422638899200)
* [Notifying a Linked Data publisher that their triple store was analyzed by an accepted paper](https://twitter.com/timrdf/status/473178081294053377)
* [Notifying the PROV-AQ authors about a paper implementing PROV Pingback](https://twitter.com/timrdf/status/467760459517808640)
* TODO: PB the fact that http://prefix.cc/bk extended PROV. Find out, see that it's an ontology extension of an ontology in LOV, tell them, and get it to appear at http://lov.okfn.org/dataset/lov/details/vocabulary_prov.html
* [Telling the git2prov.org authors that we're rehosting their service](https://twitter.com/timrdf/status/475935385869369344)
* [Telling the git2prov.org authors that we applied their tool to our Linked Data site's repository](https://twitter.com/timrdf/status/476016999622258690)

### Questions at Talk

([Notes for the event](https://github.com/timrdf/provenanceweb/wiki/IPAW-2014))

* Q: What about looking for extensions of PROV in your search? Most application use extensions, not PROV directly...
   * A(online): Yes, this needs to be done. Against */sparql not just on datahub.io listings or in OpenLink's LODCache.
   * A(offline): How to find all extensions of PROV? Those listed at http://lov.okfn.org/dataset/lov/details/vocabulary_prov.html only grows when someone manually submits to the curators, who manually include it. It automatically includes any vocab that a listed vocab uses, but that's the *wrong direction* when trying to find *extensions*.
* Q: What about security issues?
    * A(online): I scared to death of the potential for abuse of pingback. Some good work to do here. Centers around the fact that you're retrieving any URL that someone gives you via pingback. I don't keep the service up because of this risk.
* Q: OPeNDAP is awesome, but what about the larger workflow that a user goes about to do their job? (OPeNDAP is just the query selection, something inevitably gets computed later).
    * A(online): I'm not aware of the abstract workflow that a typical OPeNDAP user goes through, but if I were to tackle it to support them with a more complete provenance-enabled system, I would start with my abstract workflow and data organization paradigm called "Situated Computation" (of which [SDV Organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization) is one part). The advantage here is flexibility for the user to do that they need, but with some underlying version control, some methodological structure, and "Linked [meta]Data + PROV" "for free" from the [Prizms](https://github.com/timrdf/prizms/wiki) Linked Data publishing platform.

### Glossary

* CKAN - Comprehensive Knowledge Archive Network. http://ckan.org
* DCAT - Data Catalog Vocabulary. http://www.w3.org/TR/vocab-dcat/
* DOAP - Description of a Project. http://en.wikipedia.org/wiki/DOAP
* HTML - HyperText Markup Language. http://en.wikipedia.org/wiki/HTML
* HTTP - Hypertext Transfer Protocol. http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol
* LiDAR - Light Detection and Ranging. http://oceanservice.noaa.gov/facts/lidar.html
* RDF - Resource Description Framework. http://www.w3.org/TR/REC-rdf-syntax/
* SPARQL - SPARQL Query Language for RDF. http://www.w3.org/TR/sparql11-overview/
* SVN - Subversion. http://svnbook.red-bean.com/
* PROV-O - The PROVenance interchange Ontology. http://www.w3.org/TR/prov-o/
* URI - Uniform Resource Identifier. http://en.wikipedia.org/wiki/Uniform_resource_identifier
* URL - Uniform Resource Locator. http://en.wikipedia.org/wiki/Uniform_resource_locator
* USGS - United States Geological Survey. http://www.usgs.gov/
* VoID - Vocabulary of Interlinked Data. http://www.w3.org/TR/void/
* XML - eXtensible Markup Language. http://www.w3.org/XML/
* XSLT - XSL Transformations http://www.w3.org/TR/xslt

(this page's bitly: http://bit.ly/lebo-ipaw-2014, http://bit.ly/prov-pingback-via-twitter)

http://opendap.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+foaf%3A++++%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0APREFIX+prov%3A++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0APREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fhost_input+%3Fclient_copy+%3Fclient_derivation+%3Fformat+%3FF%0D%0Awhere+%7B%0D%0A++%3Fhost_response+++++++++++++++++++++++++++++++++++++++++++++++++++%0D%0A++++foaf%3AisPrimaryTopicOf+%3Chttp%3A%2F%2Fopendap.tw.rpi.edu%2Fsource%2Fus%2Fdataset%2Fopendap-prov%2Fversion%2F20140304-1393967542-ab12%3E%3B+++++++++++++++++++++++++++++++++++++%0D%0A++++prov%3AwasDerivedFrom+%5B+prov%3AspecializationOf+%3Fhost_input+%5D.++++++++%0D%0A+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++%0D%0A++%3Fhost_input+++++++++++++++++++++++++++++++++++++++++++++++++++++++%0D%0A+++++%5E%28prov%3AwasDerivedFrom+%7C+prov%3AwasQuotedFrom%29++%3Fclient_copy.+++++%0D%0A++%3Fclient_copy+++++++++++++++++++++++++++++++++++++++++++++++++++++%0D%0A+++++%5E%28prov%3AwasDerivedFrom+%7C+prov%3AwasQuotedFrom%29%2B+%3Fclient_derivation.+%0D%0A++optional+%7B++%3Fformat+%5Edcterms%3Aformat+%3Fclient_derivation++++++++++++++%0D%0A++++optional+%7B%3Fformat++dcterms%3Atitle++%3FF%7D+%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on

### Subsequent related work

* http://data.dws.informatik.uni-mannheim.de/lodcloud/2014/ISWC-RDB/ finds provenance by crawling.
* The SVN XML -> PROV-O transformation has since been incorporated into https://github.com/timrdf/pvcs/wiki, where Git and Mercurial are also handled.