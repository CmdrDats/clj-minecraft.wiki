# Plugin files

```clojure
(:require [cljminecraft.files :as f])
```
Source: [files.clj](https://github.com/CmdrDats/clj-minecraft/blob/master/src/cljminecraft/files.clj)

## Description

Convenience functions for reading/writing files against a plugin. This uses, by default, the json format for reading/writing files because it translates very nicely into clojure maps.

## Usage

You can get the current data folder for a plugin with `data-folder`

```clojure
cljminecraft.core> (f/data-folder plugin)
#<File plugins/cljminecraft>
```

Write a hashmap to a file with `write-json-file`
```clojure
cljminecraft.core> (f/write-json-file plugin "mymap.json" {:name "goodmorning"})
nil
```

And read it back in with `read-json-file`:
```clojure
cljminecraft.core> (cljminecraft.files/read-json-file @clj-plugin "mymap.json")
{:name "good morning"}
```