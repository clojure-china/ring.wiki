Create a new project with [[Leiningen|http://github.com/technomancy/leiningen]].

```bash
$ lein new hello-world
$ cd hello-world
```

Add ring-core and ring-jetty-adapter as a dependencies in `project.clj`.

```clojure
(defproject hello-world "1.0.0-SNAPSHOT"
  :description "FIXME: write"
  :dependencies [[org.clojure/clojure "1.2.0"]
                 [org.clojure/clojure-contrib "1.2.0"]
                 [ring/ring-core "0.3.0-RC2"]
                 [ring/ring-jetty-adapter "0.3.0-RC2"]])
```