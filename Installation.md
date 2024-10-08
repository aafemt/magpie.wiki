1. Copy the library and configuration file into Firebird plugins subdir.
2. Add 'Magpie' (case is important on Linux) to `Providers` list in firebird.conf.

Also it is recommended to add this section into `plugins.conf`:
```
Plugin = Magpie {
    Required = true
}
```
