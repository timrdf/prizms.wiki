### What is first

* SemantEco has a webapp GUI for authoring [csv2rdf4lod enhancements](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-tweak-enhancement-parameters), source code [here](https://github.com/ewpatton/SemantEco/tree/develop/annotator-webapp). 
* Our notes on SemantEco using Prizms are [here](https://github.com/ewpatton/SemantEco/wiki/Using-Prizms).

### What we will cover

This page describes how Prizms incorporates the SemantEco's csv2rdf4lod annotator webapp UI.

### Let's get to it!

[archive.zip](https://orion.tw.rpi.edu/jenkins/job/semanteco-prizms-support/lastStableBuild/edu.rpi.tw.escience%24semanteco-annotator-webapp/artifact/*zip*/archive.zip) expands to:

```
semanteco-annotator-webapp/archive/edu.rpi.tw.escience/semanteco-annotator-webapp/4.2-SNAPSHOT/semanteco-annotator-webapp-4.2-SNAPSHOT.war
semanteco-annotator-webapp/archive/edu.rpi.tw.escience/semanteco-annotator-webapp/4.2-SNAPSHOT/semanteco-annotator-webapp-4.2-SNAPSHOT.pom
```

Get it to `/var/lib/tomcat6/webapps/semanteco-annotator-webapp-4.2-SNAPSHOT.war` and it'll be available at http://hub.tw.rpi.edu:8080/semanteco-annotator-webapp-4.2-SNAPSHOT (rename the jar to get a better URL).

### What is next