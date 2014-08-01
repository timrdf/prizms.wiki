Linking Open Vocabularies is **amazing**. Just visit http://lov.okfn.org/dataset/lov/ and search for classes and properties that you can reuse for your next Linked Data modeling project (For example, [search "Blog"](http://lov.okfn.org/dataset/lov/search/#s=Blog)). STOP reinventing terms, and cut down your overhead for creating, documenting, hosting, and supporting terms that you need but may already exist and are in use.

They also maintain a page for each vocabulary. For example, [for PROV-O](http://lov.okfn.org/dataset/lov/details/vocabulary_prov.html), you can see vocabularies that extend the W3C Recommendation. This page also shows some nice curation reviews that the LOV crew makes. You can also [suggest](http://lov.okfn.org/dataset/lov/suggest/) a vocabulary for them to include in their catalog.

LOV expects [some conventions](http://lov.okfn.org/dataset/lov/Recommendations_Vocabulary_Design.pdf) for the vocabularies that they catalog. Believe me, Bernard has bugged me more than once for the vocabularies that I've produced.

The LOV SPARQL Endpoint is at http://lov.okfn.org/endpoint/lov. [This query](http://lov.okfn.org/endpoint/lov?query=PREFIX+rdf:%3Chttp://www.w3.org/1999/02/22-rdf-syntax-ns%23%3E%0D%0APREFIX+xsd:%3Chttp://www.w3.org/2001/XMLSchema%23%3E%0D%0APREFIX+dcterms:%3Chttp://purl.org/dc/terms/%3E%0D%0APREFIX+rdfs:%3Chttp://www.w3.org/2000/01/rdf-schema%23%3E%0D%0APREFIX+owl:%3Chttp://www.w3.org/2002/07/owl%23%3E%0D%0APREFIX+skos:%3Chttp://www.w3.org/2004/02/skos/core%23%3E%0D%0APREFIX+foaf:%3Chttp://xmlns.com/foaf/0.1/%3E%0D%0APREFIX+void:%3Chttp://rdfs.org/ns/void%23%3E%0D%0APREFIX+bibo:%3Chttp://purl.org/ontology/bibo/%3E%0D%0APREFIX+vann:%3Chttp://purl.org/vocab/vann/%3E%0D%0APREFIX+voaf:%3Chttp://purl.org/vocommons/voaf%23%3E%0D%0APREFIX+frbr:%3Chttp://purl.org/vocab/frbr/core%23%3E%0D%0APREFIX+lov:%3Chttp://lov.okfn.org/dataset/lov/lov%23%3E%0D%0APREFIX+rev:%3Chttp://purl.org/stuff/rev%23%3E%0D%0A%0D%0ASELECT+DISTINCT+%3Fv+%3Fp%0D%0AWHERE{%0D%0A+++++++++%3Fv++%3Fp++%3Chttp://www.w3.org/ns/prov%23%3E+.%0D%0A+++++++++%3Fv+a+voaf:Vocabulary.%0D%0A%0D%0A}++%0D%0AORDER+BY+%3Fv+%3Fp&format=HTML) will give the vocabularies that extend PROV:

```
PREFIX voaf:<http://purl.org/vocommons/voaf#>

SELECT DISTINCT ?v ?p
WHERE{
         ?v  ?p  <http://www.w3.org/ns/prov#> .
         ?v a voaf:Vocabulary.

}  
ORDER BY ?v ?p
```

### Essential core for their model

http://lov.okfn.org/dataset/lov/lov#LOV is the top-level [voaf](http://prefix.cc/voaf):VocabularySpace.
Instances of voaf:VocbularySpace have dcterms:hasPart of either other voaf:VocabularySpace or "bottoms out" at the external URIs for voaf:Vocabulary.