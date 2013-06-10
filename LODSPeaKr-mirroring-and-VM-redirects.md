### What we want 

First principle: We never want to see `http://provenanceweb.tw.rpi.edu/` in any URI that a client sees. Our namespace is `http://provenanceweb.org`.

We want to publish the following triple as Linked Data:

```
http://provenanceweb.org/format/mime/application/1d-interleaved-parityfec
   a http://purl.org/dc/terms/FileFormat .
```

When we request that URI, we want to end up at:

* http://provenanceweb.org/format/mime/application/1d-interleaved-parityfec.html if we're a human, or
* http://provenanceweb.org/format/mime/application/1d-interleaved-parityfec if we request non-human representations.

(both of those destinations are in `http://provenanceweb.org`)

### What we get

When we request http://provenanceweb.org/format/mime/application/1d-interleaved-parityfec we get a redirect to a URI within the `http://provenanceweb.tw.rpi.edu` namespace. This latter namespace should never been seen by our audience, since it's distracting at best.

```
curl -I http://provenanceweb.org/format/mime/application/1d-interleaved-parityfec
HTTP/1.1 303 See Other
Date: Mon, 10 Jun 2013 15:54:34 GMT
Server: Apache/2.2.14 (Ubuntu)
X-Powered-By: PHP/5.3.2-1ubuntu4.18
Vary: Accept-Encoding
Content-Type: text/html
Via: 1.1 provenanceweb.org
Location: http://provenanceweb.tw.rpi.edu/format/mime/application/1d-interleaved-parityfec.html
```

http://provenanceweb.org/instances/dcterms:FileFormat lists a bunch of instance URIs, including http://provenanceweb.tw.rpi.edu/format/mime/application/1d-interleaved-parityfec

### settings.inc.php#basedir

Changing

```
$conf['basedir'] = 'http://provenanceweb.blah.rpi.edu/';
```

and re-requesting results in a redirect to within `http://provenanceweb.blah.rpi.edu`:

```
curl -I http://provenanceweb.org/format/mime/application/1d-interleaved-parityfec
HTTP/1.1 303 See Other
Date: Mon, 10 Jun 2013 16:02:52 GMT
Server: Apache/2.2.14 (Ubuntu)
X-Powered-By: PHP/5.3.2-1ubuntu4.18
Vary: Accept-Encoding
Content-Type: text/html
Via: 1.1 provenanceweb.org
Location: http://provenanceweb.blah.rpi.edu/format/mime/application/1d-interleaved-parityfec.html
```
