https://github.com/timrdf/prizms/issues/109

Since a prizms instance is already set up, you can copy the `~/prizms/*/.refresh-prizms-installation`, tweak the arguments, and run it from `~/`:

```
cd
cp ~/prizms/*/.refresh-prizms-installation ~/another.prizms.init
<edit ~/another.prizms.init>
cd && ./another.prizms.init
```