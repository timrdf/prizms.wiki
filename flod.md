### June 2014

Add "rootPrefix": "foo", in components/settings.json

commented out lodspeakr in /var/www/.htaccess:

```
#RewriteRule ^$ lodspeakr/index.php [L]

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{SCRIPT_FILENAME} !.*/index.php$

#RewriteRule ^(.+)$ lodspeakr/index.php?q=$1 [L]
```

### April 2014

```
$ bash < <(curl -skL http://lodspeakr.org/flod)
Initialized empty Git repository in /home/lebot/TEMP/flod/.git/
remote: Reusing existing pack: 163, done.
remote: Total 163 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (163/163), 38.23 KiB, done.
Resolving deltas: 100% (72/72), done.
(1/3) Whats your domain name? (default 'http://localhost:5001'): http://ieeevis.tw.rpi.edu

(2/3) What local namespace of your data?
(default 'http://ieeevis.tw.rpi.edu/'): 

(3/3) What is the URL of your SPARQL endpoint?
(default http://ieeevis.tw.rpi.edu/sparql): 

Creating virtualenv flod_env_3060...
Loading FLOD requirements
Unknown option: q
Unknown option: r

Unknown or unsupported command 'install'
Writing start.sh
Copying default components


-----------------------------
To run FLOD, run:
# cd flod
# ./start.sh
-----------------------------
```

Tried proxy pass:

```
  ProxyPass /flod http://localhost:5001
  ProxyPassReverse /flod http://localhost:5001
  <Location /flod>
          Order allow,deny
          allow from all
          ProxyHTMLURLMap http://localhost:5001/ /
          SetOutputFilter proxy-html
  </Location>
```

### Jan 2014

```
git clone https://github.com/alangrafu/flod.git
cd flod
python server.py
```

port 5001, configuration is in settings.json

https://gist.github.com/alangrafu/9241581

dependencies: pip, virtualenv, flask, jinja and sparqlwrapper