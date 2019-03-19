These are bugs I know of that affect various versions of [`source-map`](https://github.com/mozilla/source-map).

## Crash on null source in an indexed map

| Affected versions | Unknown if affected | Known unaffected |
|-|-|-|
|  0.5.0 <= x <= 0.6.1 | < 0.5.0 | >= 0.7.0 |

| Version | Source code link |
|-|-|
| 0.5.7 | [source-map-consumer.js:1043](https://github.com/mozilla/source-map/blob/326dd955a366569759d9537ef5f0f167c89d92d2/lib/source-map-consumer.js#L1043) |

### Context

When parsing an indexed map, `IndexedSourceMapConsumer.prototype._parseMappings` loops over all mappings in order to deduplicate source paths, remapping the source indices in individual mappings in the process.

### Buggy behaviour

When this code encounters a mapping that has no source index, which is legal per the spec (e.g. `A`), it throws an error. An example source map that reproduces this on affected versions is [indexed-null-source.json](https://github.com/motiz88/source-map-tests/blob/master/fixtures/indexed-null-source.json).

### Expected behaviour

The code should not crash. A `source` value of `null` should be left as-is.


## Corrupted source paths set in an indexed map

| Affected versions | Unknown if affected | Known unaffected |
|-|-|-|
|  0.7.0 <= x <= 0.7.3 | - | < 0.7.0, 0.8.0-beta.0 |

| Version | Source code link |
|-|-|
| 0.7.0 | [source-map-consumer.js:1103](https://github.com/mozilla/source-map/blob/86d105bfda30fc71aba95c21f2e665a384b5b69f/lib/source-map-consumer.js#L1103) |
| 0.7.3 | [source-map-consumer.js:1051](https://github.com/mozilla/source-map/blob/b2171d58e90e64472b0e858013c0cc5f6772a83d/lib/source-map-consumer.js#L1051) |

### Context

When parsing an indexed map, `IndexedSourceMapConsumer.prototype._parseMappings` loops over all mappings in order to deduplicate source paths, remapping the source indices in individual mappings in the process.

### Buggy behaviour

This code ignores the `source` field in all mappings and builds an incorrect source set consisting of the nonexistent path `"."`. An example source map that reproduces this on affected versions is [indexed-sources.json](https://github.com/motiz88/source-map-tests/blob/master/fixtures/indexed-sources.json).

### Expected behaviour

The code should use the `source` field and build a set consisting only of paths that were found in the input.




## Crash on null name in an indexed map

| Affected versions | Unknown if affected | Known unaffected |
|-|-|-|
|  0.5.0 <= x <= 0.5.7 | < 0.5.0 | >= 0.6.0 |

| Version | Source code link |
|-|-|
| 0.5.6 | [source-map-consumer.js:1050](https://github.com/mozilla/source-map/blob/aa0398ced67beebea34f0d36f766505656c344f6/lib/source-map-consumer.js#L1050) |

### Context

When parsing an indexed map, `IndexedSourceMapConsumer.prototype._parseMappings` loops over all mappings in order to deduplicate source identifier names, remapping the name indices in individual mappings in the process.

### Buggy behaviour

When this code encounters a mapping that has no name index, which is legal per the spec, it throws an error. An example source map that reproduces this on affected versions is [indexed-null-name.json](https://github.com/motiz88/source-map-tests/blob/master/fixtures/indexed-null-name.json).

### Expected behaviour

The code should not crash. A `name` value of `null` should be left as-is.



## Incorrect null check of name in an indexed map

| Affected versions | Unknown if affected | Known unaffected |
|-|-|-|
| 0.6.0 <= x <= 0.6.1 | - | <= 0.5.7, >= 0.7.0 |

| Version | Source code link |
|-|-|
| 0.6.0 | [source-map-consumer.js:1095](https://github.com/mozilla/source-map/blob/83d389f62d80344aec4f60aaba649c76cdc002bb/lib/source-map-consumer.js#L1095) |


### Context

When parsing an indexed map, `IndexedSourceMapConsumer.prototype._parseMappings` loops over all mappings in order to deduplicate source identifier names, remapping the name indices in individual mappings in the process.

### Buggy behaviour

Because of a sketchy `null` check, when this code encounters a mapping whose name index is `0`, it doesn't add it to the combined set of names. An example source map that reproduces this on affected versions is [indexed-1st-name.json](https://github.com/motiz88/source-map-tests/blob/master/fixtures/indexed-1st-name.json).

### Expected behaviour

The code should only skip actual `null` or `undefined` name indices, and treat `0` the way it does nonzero indices.


## `originalPositionFor` parameter ranges are different for indexed and non-indexed maps

All versions supporting indexed maps are affected!

### Context

The `SourceMapConsumer` class has an abstract `originalPositionFor` method which translates generated positions (line:column) to original positions. Per documentation, column numbers in the API are always 0-based.

### Buggy behaviour

When used on an indexed map, `originalPositionFor` treats the column number as 1-based for the purpose of locating its containing section. This is inconsistent with the docs and with the behaviour for non-indexed maps.

### Expected behaviour

`originalPositionFor` should consistently input and output column numbers as 0-based.