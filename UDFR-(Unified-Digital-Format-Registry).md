## What is first

* [[PRONOM]] joined forces with GDFR ([Global Digital Format Registry](http://www.gdfr.info/index.html)) to create UDFR (Unified Digital Format Registry). We grabbed file formats from [[PRONOM]] before we found out about UDFR.

## What we will cover

What UDFR is and how we can use it. We start by talking about accessing their contents (which is proving difficult).

## Let's get to it!

* The ontology can be downloaded from http://udfr.org/onto/onto.rdf
    * It has many instances defined, whose URIs are varied. Some are fragIDs, some are to LOC, some are to purl.org.
* The only outward-facing data seems to be through http://udfr.org/registry
* They don't follow the VoID convention: http://udfr.org/void.ttl 404s
* The [manual](http://udfr.org/docs/UDFR-Users-Guide-v1.0.0.pdf) points to http://udfr.org/ontowiki/sparql, but responds with no content
    * A SPARQL UI: http://udfr.org/ontowiki/queries/editor/?m=http%3A%2F%2Fudfr.org%2Fudfr%2F
    * Looks like this works too: http://udfr.org/ontowiki/queries/editor
* The manual lists some instance counts of [[PRONOM]] when they grabbed it in Feb 2012 - it looks like there's more available that I didn't get.
* Some URIs fail the [vapour check](http://validator.linkeddata.org/vapour?uri=http%3A%2F%2Fpurl.org%2FNET%2Fmediatypes%2Fvideo%2FMP4V-ES&defaultResponse=dontmind&userAgent=vapour.sourceforge.net)
* LOC's URIs pass the [vapour check](http://validator.linkeddata.org/vapour?uri=http%3A%2F%2Fid.loc.gov%2Fvocabulary%2Fiso639-2%2Fpro&defaultResponse=dontmind&userAgent=vapour.sourceforge.net) and [RDF validator](http://www.w3.org/RDF/Validator/ARPServlet?URI=http%3A%2F%2Fid.loc.gov%2Fvocabulary%2Fiso639-2%2Fpro.rdf)

From what I've seen so far, it seems like a fruitless endeavor to attempt to reuse UDFR. There's just too many things wrong with it.