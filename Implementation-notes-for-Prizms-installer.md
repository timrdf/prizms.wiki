This page contains notes for implementing [bin/install.sh](https://github.com/timrdf/prizms/blob/master/bin/install.sh); see [[Installing Prizms]] for how to use it.

```
if bootstrapping
   install git
   git clone
else
   usage
   parameters

   function change_source_me 
   function offer_install_aptget 
   function enable_apache_module
   function enable_htaccess 
   function restart_apache

   interview parameters (project-user, repo, upstream, person-uri, source-id, base-uri, datahub-id)
   recap parameters

   if not exists user
d     create user

   git clone csv2rdf4lod, datafaqs, vsr, etc.

   pushd; cd
      pushd prizms
         if not exists repo-dir
            if not: git config global email
            if not: ssh key
            git clone repo
         if exists repo-dir
            pushd repo-dir
               .refresh
               git pull repo
               confirm: create default directories if not exist
               data/source/.gitignore

```