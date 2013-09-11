### What is first

* pr-neighborlod.sh is a [Secondary Derived Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Dataset)

### What we will cover


### Let's get to it!

[unknown-domain.rq](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-neighborlod/unknown-domain.rq) queries the Prizms node's SPARQL endpoint to find URIs that have not yet been analyzed by `pr-neighborlod.sh`.

vsr-follow.sh described at https://github.com/timrdf/vsr/wiki/Content-augmentation

Considers a URI to be "internal" if it is within [CSV2RDF4LOD_HOME](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_HOME) or the namespace that [CSV2RDF4LOD_HOME](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_HOME) redirects to during an HTTP request.

### What is next