### What is first

* Prizms uses [pr-spobal-ng.sh](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-spobal-ng.sh) to produce the [SPO Balance](https://github.com/timrdf/vsr/wiki/SPO-Balance) of all named graphs in its SPARQL endpoint.
* `pr-spobal-ng.sh` follows csv2rdf4lod-automation's [Trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers) and [Automated creation of a new Versioned Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Automated-creation-of-a-new-Versioned-Dataset) patterns.
* `pr-spobal-ng.sh` is one of many [Secondary Derived Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets)s.

### What we will cover


### Let's get to it!

[pr-spobal-ng.sh](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-spobal-ng.sh) is a script that a Prizms node uses to self-analyze the RDF graph structure of all named graphs within its own SPARQL endpoint. The results of this analysis form a new dataset and are served in the same way as all other datasets in a Prizms node (with "SDV" organization, VoID/DCTerms/DCAT metadata, full RDF dump files, provenance of endpoint load, etc.)

First, enable the dataset:
```
$cd data/source
$pr-enable-dataset.sh pr-spobal-ng
Created us/pr-spobal-ng/version/retrieve.sh
```

Finding the named graphs that need to be summarized, avoiding named graphs that are themselves summaries.

```
prefix sd:   <http://www.w3.org/ns/sparql-service-description#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix void: <http://rdfs.org/ns/void#>
prefix vsr:  <http://purl.org/twc/vocab/vsr#>

select distinct ?unsummarized
where {

  # Summarize any named graph ...
  graph ?unsummarized {
     [] a []
  }

  filter not exists {
     # ... that has not been summarized [in another graph] ...
     graph ?summary {
        ?spo a vsr:SPODataset; prov:wasDerivedFrom [ sd:name ?unsummarized ] .
     }
  }
  filter not exists {
     # ... and is not a summary itself.
     graph ?unsummarized {
        ?spo a vsr:SPODataset; prov:wasDerivedFrom [ sd:name [] ] .
     }
  }
  filter(?unsummarized != <http://www.openlinksw.com/schemas/virtrdf#>)
  filter(?unsummarized != <http://www.w3.org/2002/07/owl#>)
}
```

Use [cache-queries.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-cache-queries.sh) to get the query results against our own endpoint.

Query endpoint [CSV2RDF4LOD_PUBLISH_VIRTUOSO_SPARQL_ENDPOINT](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD-environment-variables)

Dataset is maintained at `data/source/`[$CSV2RDF4LOD_PUBLISH_OUR_SOURCE_ID](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD-environment-variables)`/pr-spobal-ng`

`pr-spobal-ng.sh --enable` (or, equivalently, `pr-enable-dataset.sh pr-spobal-ng`) soft links `data/source/`[$CSV2RDF4LOD_PUBLISH_OUR_SOURCE_ID](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD-environment-variables)`/pr-spobal-ng/retrieve.sh` to within the local Prizms clone `~/opt/prizms/bin/`

VSR's [vsr-spo-balance.sh](https://github.com/timrdf/vsr/blob/master/bin/vsr-spo-balance.sh) is used to calculate the summary, with [arguments](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-spobal-ng.sh#L141) `vsr-spo-balance.sh -s "$endpoint" . "$sd_name"` (which says to analyze the named graph with name `"$sd_name"` located at SPARQL endpoint `"$endpoint"`). An alternative would be to ask for the sd:NamedGraph's provenance, retrieve the dump files that were loaded, and analyze them locally. Some of the java implementation is [here](https://github.com/timrdf/vsr/tree/master/src/java/edu/rpi/tw/data/rdf/sesame/querylets/summary/spobalance) -- we need to make sure all of it is committed to GitHub.

#### Limitations

* High memory usage to do summary.
* LIMIT 10,000 issue when asking the SPARQL endpoint.
* Summaries are larger than what they're summarizing.
* Summarizes are highly connected to what they are summarizing, and thus could skew other "interconnectedness" algorithms. Would want to ignore summaries in those analyses.
* The [pvload](https://github.com/timrdf/csv2rdf4lod-automation/wiki/vload) provenance is added to every named graph that's loaded. This skews the distinctions among each RDF graph. pvload should switch to making a second named graph about the loads of another.

### What is next

* [[pr-spobal-full-dump]] does the same thing as `pr-spobal-ng`, but for the full Prizms node data dump instead of for each named graph.
* [[pr neighborlod]]