### What is first


### What we will cover

This page describes how to install Prizms. It uses data.melagrid.org as an example.

### Let's get to it!

* The original [EBI site](http://www.ebi.ac.uk/arrayexpress/browse.html?keywords=melanoma) lists datasets that we would like to integrate.
* The CKAN instance http://data.melagrid.org will maintain an analogous list of datasets.
* The CKAN entry http://data.melagrid.org/en/dataset/e-geod-33614 is an example that is created from one of EBI's dataset.
* The melagrid prizms will use the github repository https://github.com/jimmccusker/melagrid to maintain its code and metadata.

The steps:

* Step 1: if you don't have git, install it with `sudo apt-get install git-core`
* Step 2: Choose wherever you'd like to install Prizms:
    * e.g. `cd ~/opt`
* Step 3: Clone Prizms: `$ git clone git://github.com/timrdf/prizms.git`
    * e.g. `git clone git://github.com/timrdf/prizms.git`
* Step 4: Run the installer's `--help` for an overview
    * e.g. `lebot@melagrid:~/opt$ prizms/bin/install.sh --help`

### What is next