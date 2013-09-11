### What is first

* pr-neighborlod.sh is a [Secondary Derived Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Dataset)

### What we will cover


### Let's get to it!

* Creates a new version.
* Submits [unknown-domain.rq](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-neighborlod/unknown-domain.rq) to the Prizms node's SPARQL endpoint to find URIs that have not yet been analyzed by `pr-neighborlod.sh`.
* Considers a URI to be "internal" if it is within [CSV2RDF4LOD_HOME](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_HOME) or the namespace that [CSV2RDF4LOD_HOME](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_HOME) redirects to during an HTTP request.
* Uses [vsr-follow.sh](https://github.com/timrdf/vsr/wiki/Content-augmentation) to walk the `dcterms:references` objects.

### What is next