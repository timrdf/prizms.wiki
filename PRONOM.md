The [DROID (Digital Record and Object Identification)](http://digital-preservation.github.com/droid/) tool reports formats that are maintained by [PRONOM](http://www.nationalarchives.gov.uk/aboutapps/pronom/), which reinvented a form of content negotiation that needs to be reverse engineered that we discuss on this page. PRONOM is part of [PREMIS](http://www.loc.gov/standards/premis/tools.html).

DROID has a [github](http://digital-preservation.github.com/droid/), [Google Group](https://groups.google.com/forum/?fromgroups#!forum/droid-list), and [Wikipedia section](http://en.wikipedia.org/wiki/PRONOM_technical_registry#DROID).

PRONOM has a draft [RDFS schema](http://test.linkeddatapronom.nationalarchives.gov.uk/vocabulary/pronom-vocabulary.htm) and [SPARQL endpoint](http://test.linkeddatapronom.nationalarchives.gov.uk/sparql/endpoint.php). (discussed [here](http://labs.nationalarchives.gov.uk/wordpress/index.php/2011/01/linked-data-and-pronom/))

As a result of a lot of the work described below, we now host URIs for every file format that PRONOM offers, plus those from IANA and from a few other sources, at http://provenanceweb.org/instances/dcterms:FileFormat.

http://prefix.cc/pronom

## Descriptions of file formats:

When the DROID output uses format identifier `263`, the page source of http://www.nationalarchives.gov.uk/pronom/fmt/263 contains the form data that can used to obtain XML or CSV descriptions of the format:

```
<form action=​"/​PRONOM/​Format/​proFormatDetailListAction.aspx" id=​"frmSaveAs" name=​"SaveAs" method=​"post">​
  <input type=​"hidden" id=​"hidSaveFormAction" name=​"strAction"       value>​
  <input type=​"hidden"                        name=​"strFileFormatID" value=​"1001">
​</form>​
```

The following curl command will retrieve an XML description of format `263`. The same can be done for CSV by changing the value of `strAction`. Unfortunately, the `strFileFormatID` does not match the format identifier, so we have to work through the HTML page to determine the command. The following command is one line; remove the `\`.

```
curl -F strAction='Save As XML' -F strFileFormatID=1001 \
http://www.nationalarchives.gov.uk/PRONOM/Format/proFormatDetailListAction.aspx
```
The curl command returns:

```
<?xml version="1.0" encoding="utf-8"?>
<PRONOM-Report xmlns="http://pronom.nationalarchives.gov.uk">
  <report_format_detail>
    <FileFormat>
      <FormatID>1001</FormatID>
      <FormatName>Microsoft Works Spreadsheet for DOS</FormatName>
      <FormatVersion>3a</FormatVersion>
      <FormatAliases>
      </FormatAliases>
      <FormatFamilies>
      </FormatFamilies>
      <FormatTypes>Spreadsheet</FormatTypes>
...
```

and the CSV version returns:

```
"File Format ID","Format Name","Format Version","Other names","Identifiers: Type, Identifier","Format Families","Classification","Disclosure","Description","Technical Environment","Orientation","Byte Orders","Related File Formats: Relationship Type, Related Format ID, Related Format Name, Related Format Version","Release Date","Withdrawn Date","Developers: Developer ID, Developer Name","Support: Support ID, Support Name","Provenance Source ID","Provenance Source Name","Provenance Source Date","Provenance Description","Last Updated Date","Format Note","Documents: Document ID, Display Text, Document Type, Availability, Availability Note, 'Authors: Author ID, Author Name', Publication Date, Title, 'Publishers: Publisher ID, Publisher Name', 'Document Identifiers: Type, Identifier', Document Rights, Document Note","External Signatures: Signature ID, Signature Type, Signature","Internal Signatures: Signature ID, Signature Name, Signature Description, 'Byte Sequence: Position Type, Offset, Byte ordering, Value'","Compression Types: Compression ID, Compression Name, Compression Version, Compression Other Names, 'Compression Identifiers: Type, Identifier', Family, Description, Lossiness, Release Date, Withdrawn Date, 'Developers: Developer ID, Developer Name', 'Support: Support ID, Support Name', Compression Documentation, Compression Rights, Compression Note","Character Encodings: Encoding ID, Encoding Name, Encoding Version, Encoding Aliases, 'Encoding Identifiers: Type, Identifier', Family, Description, Code Page, Code Unit Width, Encoding Form Width, Release Date, Withdrawn Date, 'Developers: Developer ID, Developer Name', 'Support: Support ID, Support Name', Encoding Documentation, Encoding IPR, Encoding Note","Rights: IPR ID, IPR Type, IPR Date, 'Owners: Owner ID, Owner Name', IPR Jurisdiction, Licence Details, 'IPR Identifiers: Type, Identifier', IPR Note","Reference Files: Reference File ID, Reference File Name, 'Reference File Identifiers: Type, Identifier', Reference File Description, Reference File Documentation, Reference File Rights, Reference File Note","Properties: Name, Description, Type, Value, Minimum Value, Maximum Value, Risk, High Risk" 
"1001","Microsoft Works Spreadsheet for DOS","3a","","PUID,fmt/263;","","Spreadsheet","","PUID deprecated. Please see fmt/166: Microsoft Works Spreadsheet 1-5","","Text","","","","","","","1","Digital Preservation Department / The National Archives","25 Feb 2010","","25 Feb 2010","","","981,File extension,wks;","","","","","",""
```



Using the same pattern as above, the following POST will obtain the description of format http://www.nationalarchives.gov.uk/pronom/fmt/17

```
curl -F strAction='Save As XML' -F strFileFormatID=616 \
http://www.nationalarchives.gov.uk/PRONOM/Format/proFormatDetailListAction.aspx
```

## Gather them all

It would be nice to have all format descriptions. We could do so by following these steps:

* 1) Find all formats mentioned in our DROID output (e.g. `263`)
* 2) Retrieve http://www.nationalarchives.gov.uk/pronom/fmt/{FMT} as HTML
* 3) Parse the HTML for the format's `strFileFormatID`
* 4) Retrieve the XML and CSV descriptions of the format using the curl command pattern above.

* 1 could be done in a variety of ways.
    * Many formats are listed in the HTML of PRONOM's [release notes](http://www.nationalarchives.gov.uk/aboutapps/pronom/release-notes.xml). 
    * It seems that all formats are listed in e.g. [DROID_SignatureFile_V65.xml](http://www.nationalarchives.gov.uk/documents/DROID_SignatureFile_V65.xml)`//FileFormat[@PUID]`. The latest signature file can be found in [this listing](http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm).
    * Grabbing the PUID column from DROID's output will give the formats that you've found locally.
* 2+3 could be done in a SADI service that annotates with pronom:strFileFormatID property
* 4 could be done with [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh)

They are now all gathered at `utilities/droid/source/nationalarchives-gov-uk/pronom/version/2012-Oct-25/source`

## Running DROID from the command line

([cr-droid.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-cr-droid.sh) wraps this functionality.)

The GUI tosses a lot of java exceptions that prevent DROID from profiling the files. Hopefully the command line interface will circumvent these issues. Fortunately, the GUI gives documentation on how to do that. According to [Ross Spencer](https://groups.google.com/forum/?fromgroups=#!topic/droid-list/9n8kpJoWxzU), *"The best way to access help about how to use the command line is from the DROID GUI navigating to: `Help -> Help -> Profiling your files -> Command line control`."*

The documentation doesn't make it obvious where the executable is. It is (from [the zip](https://github.com/downloads/digital-preservation/droid/droid-binary-6.1-bin.zip) mentioned [here](http://digital-preservation.github.com/droid/)):

```
droid-binary-6.1-bin$ java -Xmx2048m -jar droid-command-line-6.1.jar
```

Some useful arguments:

```
bash-3.2$ java -Xmx2048m -jar droid-command-line-6.1.jar --version
6.1

bash-3.2$ java -Xmx2048m -jar droid-command-line-6.1.jar --download-signature-update
No signature updates are available

bash-3.2$ java -Xmx2048m -jar droid-command-line-6.1.jar --list-signature-files
Type: Container Version:  20120828  File name: container-signature-20120828.xml
Type: Binary Version:  63  File name: DROID_SignatureFile_V63.xml
Type: Binary Version:  65  File name: DROID_SignatureFile_V65.xml
```

It's not clear where DROID stores the signature files locally (answer: `~/.droid6`). They are listed [here](http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm).

It's not clear where DROID stores the container signature files locally (answer): `~/.droid6`). One is available in github as [container-signature-20120828.xml](https://raw.github.com/digital-preservation/droid/master/droid-container/src/main/resources/container-signature-20120828.xml).

### Running in No Profile Mode

My best stab at running in No Profile mode (scroll right; uses [DROID_SignatureFile_V65.xml](http://www.nationalarchives.gov.uk/documents/DROID_SignatureFile_V65.xml) and [container-signature-20120828.xml](https://github.com/digital-preservation/droid/blob/master/droid-container/src/main/resources/container-signature-20120828.xml)):

```
bash-3.2$ java -Xmx2048m -jar droid-binary-6.1-bin/droid-command-line-6.1.jar --no-profile-resource  "`pwd`/droid-binary-6.1-bin" --recurse --open-archives --signature-file "`pwd`/DROID_SignatureFile_V65.xml"
--container-file "`pwd`/container-signature-20120828.xml" --quiet


...
```

* The above command does not seem to accept a file name -- it seems to demand a directory name.
* The above command does not give the full output that the GUI provides; It only gives the node and its format. It does not provide, but we'd like to get:

* the file nesting structure ("parent node")
* md5 of the node
* description of the node's format

```
zip://Users/me/utilities/droid/github/snapshots/droid-binary-6.1-bin/droid-command-line-6.1.jar!/META-INF/MANIFEST.MF,Unknown
zip://Users/me/utilities/droid/github/snapshots/droid-binary-6.1-bin/droid-command-line-6.1.jar!/archive-puids.properties,Unknown
zip://Users/me/utilities/droid/github/snapshots/droid-binary-6.1-bin/droid-command-line-6.1.jar!/log4j.properties,Unknown
zip://Users/me/utilities/droid/github/snapshots/droid-binary-6.1-bin/droid-command-line-6.1.jar!/META-INF/cxf/org.apache.cxf.Logger,Unknown
zip://Users/me/utilities/droid/github/snapshots/droid-binary-6.1-bin/droid-command-line-6.1.jar!/META-INF/ui-spring.xml,fmt/101
```

## Provenance of file format assertions

```
<ui-spring.xml>

  # unqualified triple.
  dc:format       <http://www.nationalarchives.gov.uk/pronom/fmt/101>;

  # qualification of triple
  sio:has-attribute <Droid/6.1/guess-for/ui-spring.xml/1>;
.

<Droid/6.1/guess-for/ui-spring.xml/1>
   a dc:format, rdf:Statement;
   sio:references <http://www.nationalarchives.gov.uk/pronom/fmt/101>;
   prov:wasAttributedTo <Droid/6.1/looking-at/ui-spring.xml>;
.

<Droid/6.1/looking-at/ui-spring.xml>
   a prov:Agent;
   prov:specializationOf pronom:Droid/6.1;

   a prov:Attribution;
   prov:entity           pronom:Droid/6.1;
   prov:hadPlan droid:extension; # or, droid:bit-sequence-analysis
.

pronom:Droid/6.1 a prov:Agent .
```

## Converting the full DROID output to RDF

http://www.semanticdesktop.org/ontologies/nfo/

(Enhancement parameters for the full GUI-based CSV are in `lebot-rpi-edu/data-gov-copies/`, which were taken from the original `domain_instances/tw-data-gov/boulder-svn-on-boulder-datagov/source/lebot-rpi-edu/boulder-datagov-droid/version/2012-Nov-28`)

We use [BTE](https://github.com/timrdf/DataFAQs/wiki/BTE-Between-The-Edges) vocabulary for file extension.

```
<http://logd.tw.rpi.edu/source/lebot-rpi-edu/dataset/boulder-datagov-droid/version/2012-Nov-28/412846>
   rdfs:label "412846" ;
   dcterms:identifier "412846" ;
   coin:slug "412846" ;
   nfo:belongsToContainer <http://logd.tw.rpi.edu/source/lebot-rpi-edu/dataset/boulder-datagov-droid/version/2012-Nov-28/412829> ;
   prov:atLocation <file:///Users/datagov/compare-datagov-dirs/analyze/all-raw/csv2rdf4lod/data/source/data.gov/1610/version/2009-May-18/source> ;
   nfo:fileName "source" ;
   a nfo:Folder ;
   dcterms:modified "2010-06-06T14:05:04-04:00"^^xsd:dateTime ;
   e1:extension_mismatch "false"^^xsd:boolean ;
.

<http://logd.tw.rpi.edu/source/lebot-rpi-edu/dataset/boulder-datagov-droid/version/2012-Nov-28/412855> 
   rdfs:label "412855" ;
   dcterms:identifier "412855" ;
   coin:slug "412855" ;
   nfo:belongsToContainer <http://logd.tw.rpi.edu/source/lebot-rpi-edu/dataset/boulder-datagov-droid/version/2012-Nov-28/412846> ;
   prov:atLocation <file:///Users/datagov/compare-datagov-dirs/analyze/all-raw/csv2rdf4lod/data/source/data.gov/1610/version/2009-May-18/source/Rank_Gender_Race.xls> ;
   nfo:fileName "Rank_Gender_Race.xls" ;
   e1:method "Extension" ;
   nfo:fileSize "0"^^xsd:integer ;
   a nfo:FileDataObject ;
   e1:ext "xls" ;
   dcterms:modified "2010-06-06T14:05:03-04:00"^^xsd:dateTime ;
   e1:extension_mismatch "false"^^xsd:boolean ;
   prov:specializationOf <http://logd.tw.rpi.edu/id/file/md5/d41d8cd98f00b204e9800998ecf8427e> ;
   e1:format_count "7"^^xsd:integer ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/172> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/173> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/174> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/175> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/176> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/177> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/178> ;
.
```

Jim's WWW would say:

```
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/172> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/173> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/174> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/175> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/176> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/177> ;
   dcterms:format <http://www.nationalarchives.gov.uk/pronom/fmt/178> ;
   sio:has-attribute [
      a dcterms:format;
      sio:count 7;
   ];
.
```

Nested bundles should fix:

```
implicit_has-attribute:format_62 
   a dcterms:format ;
   e1:method value_of_method:Extension ;
   e1:extension_mismatch "false"^^xsd:boolean .
```

to become:

```
implicit_has-attribute:format_62 
   a dcterms:format ;
   sio:references http://www.nationalarchives.gov.uk/pronom/x-fmt/111;
   e1:extension_mismatch "false"^^xsd:boolean;
   prov:wasAttributedTo [
      a prov:Agent, prov:Attribution;
      prov:agent <spec_of_droid>;
      prov:specializationOf <droid/6.1>;
      prov:hadPlan value_of_method:Extension ; # Extension moved to being an Agent's plan to determine the format.
   ];
.
```

## Issues

* `java.io.IOException: No space left on device (/srv/twc-healthdata/data/source/hub-healthdata-gov/drug-label-data/version/2012-Oct-10/source/ucm241597.zip)` when the drive has 5TB available.

## Reported issues

* https://github.com/digital-preservation/droid/issues/15 -p vs. --profile vs. --profile(s)
* https://github.com/digital-preservation/droid/issues/16 BeanCreationException in Java 7
    * [Installing Java 1.6 on Mac OS 10.8?](https://groups.google.com/forum/?fromgroups=#!topic/droid-list/lDWlUO58A6I)
        * http://support.apple.com/kb/DL1572 delivers improved security, reliability, and compatibility by updating Java SE 6 to 1.6.0_37.
* https://github.com/digital-preservation/droid/issues/17 github does not build
* ["Full" CSV dump from DROID command line?](https://groups.google.com/forum/?fromgroups=#!topic/droid-list/DRmKU1qyGIk)
* [is droidWorkDir == droidUserDir?](https://groups.google.com/forum/?fromgroups=#!topic/droid-list/_xdbDMa1tR8)
* [java.io.IOException: No space left on device](https://groups.google.com/forum/?fromgroups=#!topic/droid-list/DOepuVyFF6g)

## Relation to IANA's MIME Media Types

* [one](https://docs.google.com/spreadsheet/ccc?key=0An6DPgi6eOuIdDRJcVNIMmZUamVLZ3l4Q2NmWXd2VVE#gid=0) and [two](https://docs.google.com/spreadsheet/ccc?key=0ArTeDpS4-nUDdDRHOFd1VEpmaDd1eUk4YXZaN01jMFE&pli=1#gid=0) DRAFT google spreadsheets to track the mapping between PRONOM and MIME
* PRONOM formats cites some mime types.
* PRONOM is more granular, since they distinguish among versions.

## Related work 

* Nick Del Rio pointed out NASA [Giovanni](http://disc.sci.gsfc.nasa.gov/giovanni/overview/index.html) was working on something called DataProbe that was supposed to do the things DROID does, but DataProbe might not be as flexible as DROID (as far as the set of rules go for determining a format).
* [GDFR](http://www.gdfr.info/) (Global Digital Format Registry) and PREMIS joined forces to create [UDFR](http://www.udfr.org/) (Unified Digital Format Registry).
* Chris Prom's [blog feed](http://e-records.chrisprom.com/tag/pronom/) about pronom.
* Stian's [example for using dcterms:format](https://gist.github.com/stain/4635250#file-mediatypes-ttl).
* [provenanceweb file format URIs](https://github.com/timrdf/provenanceweb/wiki/File-Format-URIs)

## What's next?

* [[jmimemagic]]
* [[Apache Tika]]