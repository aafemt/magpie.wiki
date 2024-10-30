1. Copy the library and configuration file into Firebird plugins subdir.
2. Add 'Magpie' (case is important on Linux) to `Providers` list in firebird.conf:
```
Providers = Engine13,Magpie,Remote,Loopback
```

Also it is recommended to add this section into `plugins.conf` because otherwise Firebird used to ignore plugin loading errors:
```
Plugin = Magpie {
    Required = true
}
```
