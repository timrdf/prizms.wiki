### What is first

* SemantEco has a webapp GUI for authoring [csv2rdf4lod enhancements](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-tweak-enhancement-parameters), source code [here](https://github.com/ewpatton/SemantEco/tree/develop/annotator-webapp). 
* Our notes on SemantEco using Prizms are [here](https://github.com/ewpatton/SemantEco/wiki/Using-Prizms).
* The annotator code is at https://github.com/ewpatton/semanteco-annotator (Feb 2014)
* Documentation is being maintained elsewhere plus https://github.com/ewpatton/semanteco-annotator/wiki/Annotator-deployment (Mar 2014)

### What we will cover

This page describes how Prizms incorporates the SemantEco's csv2rdf4lod annotator webapp UI.

### Let's get to it!

[archive.zip](https://orion.tw.rpi.edu/jenkins/job/semanteco-prizms-support/lastStableBuild/edu.rpi.tw.escience%24semanteco-annotator-webapp/artifact/*zip*/archive.zip) expands to:

```
semanteco-annotator-webapp/archive/edu.rpi.tw.escience/semanteco-annotator-webapp/4.2-SNAPSHOT/semanteco-annotator-webapp-4.2-SNAPSHOT.war
semanteco-annotator-webapp/archive/edu.rpi.tw.escience/semanteco-annotator-webapp/4.2-SNAPSHOT/semanteco-annotator-webapp-4.2-SNAPSHOT.pom
```

Get it to `/var/lib/tomcat6/webapps/annotator.war` and it'll be available at e.g. :
* http://jefferson.tw.rpi.edu/annotator
* http://semanteco.tw.rpi.edu/annotator
* ...

This is implemented at:

* [bin/install/prizms-dependency-repos.sh](https://github.com/timrdf/prizms/blob/master/bin/install/prizms-dependency-repos.sh#L43) to retrieve the zipped .war.
* [bin/install.sh](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L1967) to move the .war into webapps directory.


Circa March 2014, Evan updated the annotator to control where it writes to disk.

e.g. `/var/lib/tomcat6/webapps/annotator/WEB-INF/classes/semanteco.properties` contains `cr.directories.data-root=java.io.tmpdir` which is probably `/tmp/tomcat6-tmp/`.
* /tmp/tomcat6-tmp/tw-rpi-edu/countries/version/2014-02-26/countrylist.csv
* /var/lib/tomcat6/webapps/annotator/RDF-data


### What is next