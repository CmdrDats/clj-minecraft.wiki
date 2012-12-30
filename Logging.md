# Logging 

```clojure
(:require [cljminecraft.logging :as log])
```
Source: [logging.clj](https://github.com/CmdrDats/clj-minecraft/blob/master/src/cljminecraft/logging.clj)

These are simply a collection of logging macros, `info`, `warn`, `bug` and `debug` that your plugin can use to output to the CraftBukkit console. Notice that the message and arguments are passed implicitly through `(format)`, so that you can use :

```clojure
(log/info "Player %s has fallen off a cliff and caused and NPE." player-name)
```

See the Java Formatter class for specifics on how the `(format)` function works : [Formatter](http://docs.oracle.com/javase/1.5.0/docs/api/java/util/Formatter.html)