### What is first


### What we will cover

This page describes how to install Prizms. It uses data.melagrid.org as an example.

### Let's get to it!

* The original [EBI site](http://www.ebi.ac.uk/arrayexpress/browse.html?keywords=melanoma) lists datasets that we would like to integrate.
* The CKAN instance http://data.melagrid.org will maintain an analogous list of datasets.
* The CKAN entry http://data.melagrid.org/en/dataset/e-geod-33614 is an example that is created from one of EBI's dataset.
* The melagrid prizms will use the github repository https://github.com/jimmccusker/melagrid to maintain its code and metadata.

The steps:

* Step 1: If you don't have git installed, install it with `sudo apt-get install git-core`
* Step 2: Choose where you'd like to install Prizms. Please choose within your user space.
    * e.g. `cd ~/opt`
* Step 3: Clone Prizms: `$ git clone git://github.com/timrdf/prizms.git`
    * e.g. `git clone git://github.com/timrdf/prizms.git`
* Step 4: Run the installer's `--help` for an overview
    * e.g. `lebot@melagrid:~/opt$ prizms/bin/install.sh --help`

```
usage: install.sh [--me <your-URI>] [--proj-user <user>] [--repos <code-repo>] [--upstream-ckan] <ckan>]

This script will determine and use the following parameters to install an instance of Prizms:

 --me            : [optional] the project administrator's URI                          (e.g. http://jsmith.me/foaf#me)
                 : the project developer's (i.e. your) user name (determined by whois) (e.g. jsmith)
                   ^- this user will need sudo privileges.
 --proj-user     : the project's                       user name                       (e.g. melagrid)
 --repos         : the project's code repository                                       (e.g. git@github.com:jimmccusker/melagrid.git)
 --upstream-ckan : [optional] the URL of a CKAN from which to pull dataset listings    (e.g. http://data.melagrid.org)
```

* Step 5: Run the installer
    * If you want to be walked through each setting, just use e.g. `lebot@melagrid:~/opt$ prizms/bin/install.sh`
    * If you know some of the settings already, specify them to avoid a lengthy interview e.g. 

```
lebot@melagrid:~/opt$ prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user melagrid --repos git@github.com:jimmccusker/melagrid.git --upstream-ckan http://data.melagrid.org --our-base-uri http://lod.melagrid.org --our-source-id melagrid-org
```

### What is next