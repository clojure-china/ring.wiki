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

Use Leiningen to download the new dependencies.

```bash
$ lein deps
```

Next, edit `src/hello_world/core.clj` and add a basic handler.

```clojure
(ns hello-world.core)

(defn handler [request]
  {:status 200
   :headers {"Content-Type" "text/html"}
   :body "Hello World"})
```

Now we're ready to connect the handler to an adapter. Start an interactive REPL using Leiningen.

```bash
$ lein repl
```

Then at the REPL, run the Jetty adapter with your handler.

```clojure
=> (use 'ring.adapter.jetty)
=> (use 'hello-world.core)
=> (run-jetty handler {:port 3000})
```

A web server will now be running at: [[http://localhost:3000/]]