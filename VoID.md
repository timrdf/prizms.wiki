Prizms nodes provide a wealth of metadata at `/void`, e.g.: http://hub.tw.rpi.edu/void (see [[Prizms Nodes]] for more). Prizms nodes use the metadata available at `/void` to populate their own datahub.io lodcloud entry (e.g. http://datahub.io/dataset/twc-hub).

#### Prizms node's void:Linksets to other LOD bubbles

#### Prizms node dataset as a doap:Project

```
<http://hub.tw.rpi.edu/void>
    a doap:Project;
    doap:repository :github_https,
                    :github_git;
.

:github_https
   a doap:GitRepository, doap:Repository;
   doap:location <https://github.com/tetherless-world/hub.git>;
   prov:alternateOf :github_git;
.

:github_git
   a doap:GitRepository, doap:Repository;
   prov:alternateOf :github_https;
   doap:location <git@github.com:tetherless-world/hub.git>;
.
````