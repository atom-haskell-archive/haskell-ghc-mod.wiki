Haskell-ghc-mod provides some API via service-hub. You can leverage this API using

```coffeescript
atom.services.consume "haskell-ghc-mod", "0.1.0", (ghc-mod) -> ...
```

Here, `ghc-mod` is an object with following methods:
* `type(source,range,callback)` runs ghc-modi type query
  * `source` is haskell source you want to query type for (actual text)
  * `range` is atom buffer `Range` object, denoting a range in source, for which you want to query type
  * `callback(arange,type)` is a callback function
    * `arange` is actual range for expression, whose type is returned (smallest range including original `range` passed to function)
    * `type` actual type
* `info(source,symbol,callback)` runs ghc-modi info query
  * `source` is haskell source you want to query info for (actual text)
  * `symbol` is a string containing symbol name you want info for
  * `callback(info,path)` is a callback function
    * `info` contains (possibly multiline) string with info for symbol
    * `path` contains path to temp. file. One would need to replace this with actual file path in message (since 0.4.3)
* `check(source,callback)` runs ghc-modi check query
  * `source` is haskell source you want to run check on (actual text)
  * `callback(point,message,file,path)` is called for every message ghc-modi produces
    * `point` is atom buffer `Point` object message relates to
    * `message` is actual message string (possibly multiline)
    * `file` is file this message relates to (since v0.4.3)
    * `path` is temp. file path. (since v0.4.3)
* `list(callback)` runs ghc-mod list
  * `callback(lines)` is a callback function
    * `lines` contains array of available module names
* `lang(callback)` runs ghc-mod lang
  * `callback(lines)` is a callback function
    * `lines` contains array of available language extensions
* `flag(callback)` runs ghc-mod flag
  * `callback(lines)` is a callback function
    * `lines` contains array of available ghc flags
* `browse(modules,callback)` runs ghc-mod browse -d <modules>
  * `modules` is an array of modules to browse
  * `callback(lines)` is a callback function
    * `lines` contains array of symbols defined in `modules`