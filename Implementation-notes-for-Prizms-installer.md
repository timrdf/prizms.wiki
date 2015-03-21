This page contains notes for implementing [bin/install.sh](https://github.com/timrdf/prizms/blob/master/bin/install.sh); see [[Installing Prizms]] for how to use it.

[if bootstrapping](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L8)
```
   install git
   git clone
```

[else](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L46)
```
   usage
   parameters

   function change_source_me 
   function offer_install_aptget 
   function enable_apache_module
   function enable_htaccess 
   function add_proxy_pass
   function rewritebase
   function restart_apache
```
* [function restart_tomcat](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L479)
* [interview parameters](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L501) (project-user, repo, upstream, person-uri, source-id, base-uri, datahub-id)
```
   recap parameters

   if not exists user
^     create user

```
* [git clone csv2rdf4lod, datafaqs, vsr, etc.](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L785)
```
   pushd $user_home/prizms
         if not exists repo-dir
^           if not: git config global email
^           if not: ssh key
            git clone repo
         if exists repo-dir
            pushd repo-dir
^              .refresh
               git pull repo
^              confirm: create default directories if not exist
^              data/source/.gitignore
^              data/source/csv2rdf4lod-source-me-for-$project_user_name.sh
^              data/source/csv2rdf4lod-source-me-on-$project_user_name.sh
^              data/source/csv2rdf4lod-source-me-as-$project_user_name.sh
               for dev, proj:
^                 data/source/csv2rdf4lod-source-me-as-$user.sh
               ~/.bashrc

^              localhost hack
```
* [install-csv2rdf4lod-dependencies.sh](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L1576)
* [install-datafaqs-dependencies.sh](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L1582)
```
               if virtuoso installed
^                 /var/lib/virtuoso/db/virtuoso.ini
^                 /etc/prizms/$project_user_name/triple-store/virtuoso/csv2rdf4lod-source-me-for-virtuoso-credentials.sh
^                 /etc/apache2/sites-available/default
^                 data/source/csv2rdf4lod-source-me-for-$project_user_name.sh#CSV2RDF4LOD_PUBLISH_SPARQL_ENDPOINT
^                 data/source/csv2rdf4lod-source-me-for-$project_user_name.sh#CSV2RDF4LOD_PUBLISH_VIRTUOSO_SPARQL_ENDPOINT
^                 data/source/csv2rdf4lod-source-me-as-$project_user_name.sh#CSV2RDF4LOD_PUBLISH_VIRTUOSO
^                 data/source/csv2rdf4lod-source-me-as-$project_user_name.sh#CSV2RDF4LOD_PUBLISH_SUBSET_SAMPLES

               if tomcat installed
^                 /etc/apache2/sites-available/default

               for dev, proj:
                  data/source/csv2rdf4lod-source-me-as-$user.sh#JENAROOT

               $www/services

^              /etc/prizms/$project_user_name/ckan/datahub.io/csv2rdf4lod-source-me-for-ckan-credentials.sh

^              data/source/csv2rdf4lod-source-me-credentials.sh

               $www/source ownership
```
    * `_` [$PROJECT_PRIZMS_HOME/repos/DataFAQs/services/.htaccess](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L2305)
```

               /etc/apache2/envvars
```
* [LODSPeaKr + config + upstream LODSPeaKr instances](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L2365)
* [robots.txt](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L2784)
* [DCAT from upstream CKAN](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L2831)
* [Secondary Derived Datasets](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L2868)
* [cr-cron.sh](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L2932)
* [Clean up and commit/push to Prizms repo](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L3027)
* [Recurse from development user to production user](https://github.com/timrdf/prizms/blob/master/bin/install.sh#L3073)


See also: [[Supported Operating Systems]]