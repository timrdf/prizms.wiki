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

#### March 2014

(Evan)

I spent the majority of my time this week getting integration tests with Sonar analysis up and running for the Annotator, which I'm glad to report are running both on my local dev machine (Mac) and our continuous integration server on orion (Linux). I've written some preliminary documentation on running and writing tests on the Annotator's wiki pages on Github [1]. When you write a test and commit it to the develop branch, it will automatically be built by our Jenkins continuous integration server [2] and the analysis of the results will be made available via our Sonar instance [3]. You can use Sonar to identify areas where we are missing code coverage and either devise tests to cover them or identify them as possible places to remove dead code. Ideally, I think this is a task that we should accomplish before the summer internships start so that we have a somewhat robust, clean solution that people can build off of. Please feel free to assist in documenting or pointing out where you have issues. The more people who poke it with a stick, the better, because it will help us identify weaknesses in the design and make the software more robust.

Thanks,
Evan

P.S. Note to Tim: This is all on the develop branch, not prizms-support. If you want the latest and greatest you should always be able to merge develop into prizms-support and push it back to Github. Jenkins will pick up on the change and rebuild that branch and make it available at the URL you already have in your Prizms script.

[1] https://github.com/ewpatton/semanteco-annotator/wiki/Development---Writing-and-Running-Annotator-Integration-Tests
[2] https://orion.tw.rpi.edu/jenkins/job/semanteco-annotator-devel/
[3] https://orion.tw.rpi.edu/sonar/dashboard/index/482?did=1


### What is next