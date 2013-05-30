### What is first

* A list of [[Prizms Nodes]]

### What we will cover

This page describes how to install Prizms. It uses data.melagrid.org as an example.

### Let's get to it!

* The original [EBI site](http://www.ebi.ac.uk/arrayexpress/browse.html?keywords=melanoma) lists datasets that we would like to integrate.
* The CKAN instance http://data.melagrid.org will maintain an analogous list of datasets.
* The CKAN entry http://data.melagrid.org/en/dataset/e-geod-33614 is an example that is created from one of EBI's dataset.
* The melagrid prizms will use the github repository https://github.com/jimmccusker/melagrid to maintain its code and metadata.

#### What you need before getting started:

* An initialized git repository. This repo will be used to version-control all dataset access and enhancement metadata. It will coordinate between your development and production environments. The repository isn't used to store data -- only its access metadata. This keeps the repository trim and enables others to replicate your work.
* A datahub.io account (and it's API Key). This will be needed to publish your Linked Data listing in http://datahub.io/tag/lod, so that it can get curated into http://datahub.io/group/lodcloud (The [LOD Cloud diagram](http://lod-cloud.net/) listing).

#### First, Bootstrap Prizms

Do one of the two:

Run the bootstrap command in bash; it performs Steps 1 and 2 in a single command:
* `cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")`

OR: 

* Step 1: Choose where you'd like to install Prizms. The location should be within your user space, and not `~/prizms` since this is where the installer puts your development environments for each prizms project. When in doubt, just use `~/opt`.
    * e.g. `mkdir -p opt; cd opt`
* Step 2: Clone Prizms: `$ git clone git://github.com/timrdf/prizms.git`
    * e.g. `git clone git://github.com/timrdf/prizms.git`
    * If you don't have git, install it with `sudo apt-get install git-core`

#### Next, See and Determine the Eight Configuration Arguments

* Step 3: Run the installer's `--help` for an overview
    * e.g. `lebot@melagrid:~/opt$ prizms/bin/install.sh --help`

```
usage: install.sh [--me <your-URI>] [--my-email <your-email>] [--proj-user <user>] [--repos <code-repo>] 
                  [--upstream-ckan <ckan>] [--our-base-uri <uri>] [--our-source-id <source-id>]
                  [--our-datahub-id]

This script will determine and use the following parameters to install an instance of Prizms:

 --me             | [optional] the project developer's  URI                              (e.g. http://jsmith.me/foaf#me)

 --my-email       |            the project developer's  email address                    (e.g. me@jsmith.me)
                  : the project developer's (i.e. your) user name (determined by whoami) (e.g. jsmith)
                  : ^- this user will need sudo privileges.

 --proj-user      | the project's                       user name                        (e.g. melagrid)

 --repos          | the project's code repository                         (e.g. git@github.com:jimmccusker/melagrid.git)

 --upstream-ckan  | [optional] the URL of a CKAN from which to pull dataset listings     (e.g. http://data.melagrid.org)
                  : see https://github.com/jimmccusker/twc-healthdata/wiki/Retrieving-CKAN%27s-Dataset-Distribution-Files

 --our-base-uri   | the HTTP namespace for all datasets in the Prizms that we are making (e.g. http://lod.melagrid.org)
                  : see https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-name

 --our-source-id  | the identifier for *us* as an organization that produces datasets.   (e.g. melagrid-org)
                  : see https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-name

 --our-datahub-id | datahub.io's CKAN identifier for this dataset.                       (e.g. melagrid)
                  : This id is for use within the namespace http://datahub.io/dataset/<our-datahub-id>.
                  : see https://github.com/jimmccusker/twc-healthdata/wiki/Listing-twc-healthdata-as-a-LOD-Cloud-Bubble

If the required parameters are not provided, the script will ask for them interactively before installing anything.
The installer will ask permission before performing each install step, so that you know what it's doing.

https://github.com/timrdf/prizms/wiki
https://github.com/timrdf/prizms/wiki/Installing-Prizms
```

The following figure illustrates the configuration arguments.

<img src="https://raw.github.com/timrdf/prizms/master/doc/diagrams/installation-parameter-dependencies.png"/>


#### Finally, Install with the Eight Configuration Arguments

* Step 4: Run the installer
    * If you want to be walked through each setting, just use e.g. `lebot@melagrid:~/opt$ prizms/bin/install.sh`
    * If you know some of the settings already, specify them to avoid a lengthy interview e.g. 

```
lebot@melagrid:~/opt$ prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user melagrid --repos git@github.com:jimmccusker/melagrid.git --upstream-ckan http://data.melagrid.org --our-base-uri http://lod.melagrid.org --our-source-id melagrid-org --our-datahub-id melagrid
```

Running as a second developer, only the URI of the person changes:

```
jimmccusker@melagrid:~/opt$ prizms/bin/install.sh --me http://tw.rpi.edu/instances/JamesMcCusker --proj-user melagrid --repos git@github.com:jimmccusker/melagrid.git --upstream-ckan http://data.melagrid.org --our-base-uri http://lod.melagrid.org --our-source-id melagrid-org --our-datahub-id melagrid
```

### What is next