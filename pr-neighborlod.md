### What is first

* pr-neighborlod.sh is a [Secondary Derived Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Dataset)

### What we will cover


### Let's get to it!

* Creates a new version.
* Submits [unknown-domain.rq](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-neighborlod/unknown-domain.rq) to the Prizms node's SPARQL endpoint to find URIs that have not yet been analyzed by `pr-neighborlod.sh`.
* Considers a URI to be "internal" if it is within [CSV2RDF4LOD_HOME](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_HOME) or the namespace that [CSV2RDF4LOD_HOME](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_HOME) redirects to during an HTTP request.

When `CSV2RDF4LOD_HOME` is http://purl.org/twc/hub (which redirects to http://hub.tw.rpi.edu),
`automatic/internal.ttl` looks like:

```
<http://purl.org/twc/hub/source/hub/dataset/pr-neighborlod/version/2013-Sep-11>
  a conversion:NeighborLODDataset .

<http://purl.org/twc/hub/source/hub/dataset/pr-neighborlod/version/2013-Sep-11>
  dcterms:references <http://purl.org/twc/hub/id/sdService2c141caa-c010-49b6-98dc-48fe377482cd> .
<http://purl.org/twc/hub/id/sdService2c141caa-c010-49b6-98dc-48fe377482cd> 
  prov:wasAttributedTo <http://purl.org/twc> .

<http://purl.org/twc/hub/source/hub/dataset/pr-neighborlod/version/2013-Sep-11> 
  dcterms:references <http://hub.tw.rpi.edu/source/hub/file/cr-void/version/2013-Sep-04/conversion/hub-cr-void-2013-Sep-04.void.ttl> .
<http://hub.tw.rpi.edu/source/hub/file/cr-void/version/2013-Sep-04/conversion/hub-cr-void-2013-Sep-04.void.ttl> 
  prov:wasAttributedTo <http://hub.tw.rpi.edu> .
```

and `automatic/external.ttl` describes all URIs that are *not* in this Prizms node's namespace:

```
<http://purl.org/twc/hub/source/hub/dataset/pr-neighborlod/version/2013-Sep-11> 
  dcterms:references <http://www.openlinksw.com/virtrdf-data-formats#default-iid> .
<http://www.openlinksw.com/virtrdf-data-formats#default-iid> 
  prov:wasAttributedTo <http://www.openlinksw.com> .

<http://purl.org/twc/hub/source/hub/dataset/pr-neighborlod/version/2013-Sep-11> 
  dcterms:references <http://www.openlinksw.com/virtrdf-data-formats#default-iid-nullable> .
<http://www.openlinksw.com/virtrdf-data-formats#default-iid-nullable> 
  prov:wasAttributedTo <http://www.openlinksw.com> .
```

* Uses [vsr-follow.sh](https://github.com/timrdf/vsr/wiki/Content-augmentation) to walk the `dcterms:references` objects.

### What is next