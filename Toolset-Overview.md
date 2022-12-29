This page serves as an overview on tools related to ERDB and a brief primer on how to use them. In short, it is a collection of tools that allow applications an easy access to various, up-to-date data of ELDEN RING.

> **NOTE**: These tools are usable but in very early stages of development. If you're planning to use there, please let me know so I can make corrections and notify you of changes, if any.

# ERDB (CLI)

The ERDB CLI tool is the application that ties everything together and generates data for other tools found on this page. Its in-dept overview is available in the [README](https://github.com/EldenRingDatabase/erdb/blob/master/README.md).

# REST API

Accessible under https://api.erdb.wiki, it provides the endpoints that applications can use to fetch data on items, armaments, icon IDs, reinforcement values, and many more.

The full docs are available under either https://api.erdb.wiki/v1/docs (interactive), or https://api.erdb.wiki/v1/redoc (non-interactive, but better UI).

### Couple of various info
* This API is properly versioned, but, for the time being, only `v1` will be used.
* Endpoints store information for any game version, but `latest` can be requested instead (as of 29.12.22: `latest` == `1.08.1`).
* `latest` will also be accessed the fastest because it's cached.
* Version needs to be in a full syntax, as specified by the docs (ex. `1.08.0` instead of `1.08`).

### Examples
* https://api.erdb.wiki/v1/latest/tools/
* https://api.erdb.wiki/v1/1.08.1/armaments/Claymore

### Future considerations
* AR calculator endpoint (by armament, armament+affinity, armament+level, armament+affinity+level).
* ID lookups: currently items are available under their name only.

# Asset storage

