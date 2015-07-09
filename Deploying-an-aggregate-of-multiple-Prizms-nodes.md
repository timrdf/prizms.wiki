https://github.com/timrdf/prizms/issues/109

Since a prizms instance is already set up, you can copy the `~/prizms/*/.refresh-prizms-installation`, tweak the arguments, and run it from `~/`:

```
cd
cp ~/prizms/<existing-prizms-instance>/.refresh-prizms-installation ~/another.prizms.init
<edit ~/another.prizms.init>
cd && ./another.prizms.init
```

Leave the `--our-base-uri ` to the original namespace, and use [CSV2RDF4LOD_BASE_URI_OVERRIDE](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD_BASE_URI_OVERRIDE) to tilt the base uri.

Shouldn't ask to `The following secondary datasets are *not* enabled:`