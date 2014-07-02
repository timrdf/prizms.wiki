Prizms nodes provide a wealth of metadata at `/void`, e.g.: http://purl.org/twc/hub/void (see [[Prizms Nodes]] for more). Prizms nodes use their own metadata at `/void` to populate their datahub.io lodcloud entry (e.g. http://datahub.io/dataset/twc-hub). So, the only way for the information to enter datahub.io is if *anybody* could have accessed the same information and submitted it themselves. This is an example of the design objective that a Prizms node is its *own third party*.

### What we will cover

This page outlines the kinds of metadata available in a Prizms node's `/void` metadata.

#### Fulfilling lodcloud's datahub.io metadata requirements

http://validator.lod-cloud.net/validate.php

#### Prizms node's void:Linksets to other LOD bubbles

#### Prizms node dataset as a doap:Project

Prizms strives for universal replicability (by oneself) and reproducibility (by others). To facilitate others' reproducibility of a given Prizms node, Prizms provides a pointer to the Git repository used to maintain all of the metadata and [triggers](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers) it uses to retrieve, prepare, convert, and publish the data it provides. Below is a sketch of the [DOAP](https://github.com/edumbill/doap/wiki) description that a Prizms node provides about its Git repository. The description below is asserted during the creation of the [One click data dump](https://github.com/timrdf/csv2rdf4lod-automation/wiki/One-click-data-dump), depending on the value of [CSV2RDF4LOD_PUBLISH_VC_REPOSITORY](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_PUBLISH_VC_REPOSITORY), which is set when [[Installing Prizms]]. 

```
@prefix doap: <http://usefulinc.com/ns/doap#>.
@prefix prov: <http://www.w3.org/ns/prov#>.

<http://purl.org/twc/hub/void>
    a doap:Project;
    doap:repository <http://purl.org/twc/hub/void/repo/git/https>,
                    <http://purl.org/twc/hub/void/repo/git>;
.

<http://purl.org/twc/hub/void/repo/git/https>
   a doap:GitRepository, doap:Repository;
   doap:location <https://github.com/tetherless-world/hub.git>;
   prov:alternateOf <http://purl.org/twc/hub/void/repo/git>;
.

<http://purl.org/twc/hub/void/repo/git>
   a doap:GitRepository, doap:Repository;
   prov:alternateOf <http://purl.org/twc/hub/void/repo/git/https>;
   doap:location <git@github.com:tetherless-world/hub.git>;
.
````

### What is next

* [cr-pingback](https://github.com/timrdf/csv2rdf4lod-automation/wiki/cr-pingback)