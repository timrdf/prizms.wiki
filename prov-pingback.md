### What is first

* The design of Prizms' prov-pingback service follows Prizms' [SDV Organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SDV-organization).
* Example implementation is running at http://opendap.tw.rpi.edu/prov-pingback.

### What we will cover

This page describes how [Prizms](https://github.com/timrdf/prizms/wiki) implements the *W3C PROV Provenance Access and Query* [pingback feature](http://www.w3.org/TR/prov-aq/#provenance-pingback).

#### Invoking prov-pingback service

As the "production user":

```
cd && python ~/opt/prizms/src/python/prov-pingback.py \
--host 192.168.1.62 \
--port 9412 --cr-base-uri=http://opendap.tw.rpi.edu \
--cr-conversion-root=/home/prizms/prizms/opendap/data/source
```

#### Implementation

Implemented with [prov-pingback.py](https://github.com/timrdf/prizms/blob/master/src/python/prov-pingback.py), using [Flask](http://flask.pocoo.org/).
* `app.run(port=1234)` [changes the Flask port](http://stackoverflow.com/questions/5085656/how-to-get-the-current-port-number-in-flask).

```
<my_figure>
  prov:wasDerivedFrom
   <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140121-1390404237-df2b/response>
```

#### Limitations

* The number of versions does not scale beyond the [filesystem's limit for number of directories permitted in a single directory](http://stackoverflow.com/questions/494730/how-many-sub-directories-should-be-put-into-a-directory).
* Potential for spam. One could query within opendap-prov to determine the URIs that would be acceptable to http://opendap.tw.rpi.edu/prov-pingback. To avoid this, we need to return an additional token that is ONLY given at request time in the HTTP Link: header. For example, http://opendap.tw.rpi.edu/prov-pingback/REQUEST-ID/REQUESTER-ID. The pairing would then need to be maintained server side and verified.
    * One possible solution is to use a [response-specific key](https://github.com/tetherless-world/opendap/issues/24), but this only ensures that the POSTEr was the GETer. It avoids crawlers finding all pingback URIs and hitting them all with stuff. It does NOT help distinguish good guy from bad guy. Another problem is if the client captures and publishes the provenance of the HTTP request and includes the header information. A bad guy could walk that provenance to find the special sauce token.

### Other materials

* Patrick West presents a design using pingback to [add provenance to OPeNDAP](http://tw.rpi.edu/media/2013/12/09/dc5e/AGU2013-IN53C-1575.pptx) Dec 2013.
* Olaf Hartig presents a [PROV-AQ overview](https://cs.uwaterloo.ca/~ohartig/files/Slides-PROV-AQ.pdf), 27 May 2013.
* The [PROV-WG](http://www.w3.org/2011/prov/wiki) discussed prov-pingback with 48 emails between 13 Nov 2012 and 20 March 2013 (according to Tim Lebo's Mail.app search "pingback" within folder "prov-wg" on 30 Jan 2014).
    * 13 in [Apr 2013](http://lists.w3.org/Archives/Public/public-prov-wg/2013Apr/)
    * 18 in [Mar 2013](http://lists.w3.org/Archives/Public/public-prov-wg/2013Mar/)
    * 13 in [Feb 2013](http://lists.w3.org/Archives/Public/public-prov-wg/2013Feb/)
    * 1 in [Dec 2012](http://lists.w3.org/Archives/Public/public-prov-wg/2012Dec/)
    * 6 in [Nov 2012](http://lists.w3.org/Archives/Public/public-prov-wg/2012Nov/)
* The term "pingback" [first appears](http://www.w3.org/Search/Mail/Public/advanced_search?keywords=pingback&hdr-1-name=subject&hdr-1-query=&hdr-2-name=from&hdr-2-query=&hdr-3-name=message-id&hdr-3-query=&period_month=&period_year=&index-grp=Public__FULL&index-type=t&type-index=public-prov-wg&resultsperpage=100&sortby=date-asc) on the mailing list [on 09 Jun 2012](http://lists.w3.org/Archives/Public/public-prov-wg/2012Jun/0248.html)
    * `Tim and [Graham] intend to continue talking about provenance pingback`
    * Though, I'm certain that Paul Groth named it.

### Related work

During the PROV-WG, Luc pointed to [Paul Groth's thesis](http://eprints.soton.ac.uk/264649/) (section 4.3.3) as an alternative to prov-pingback in [this March 2013 email](http://lists.w3.org/Archives/Public/public-prov-wg/2013Mar/0106.html).

```
4.  There is actually  some precedent here.  Someone, called Paul Groth, discussed how a client and a service
    can share the locations of the stores in which they respectively record provenance.
    See section 4.3.3 http://users.ecs.soton.ac.uk/pg03r/Thesis.pdf

    In short, transposed to the PAQ, a get request could contain a provenance-uri/provenance-service-uri indicating where provenance
     related to the current request can be found ...  linked to it, we will find the response, and any statement made by the client about
     the retrieved resource.

     No more ping back, no more posting of provenance-uris to pingback uri, just make sure you exchange
     provenance-uri/provenance-service-uri in both request and response.
```

### What is next

* See how Prizms prov-pingback is used to [add provenance to OPeNDAP requests](https://github.com/tetherless-world/opendap/wiki/PROV-Access-and-Query).