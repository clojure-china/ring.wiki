There are two common ways of developing with Ring. The easier way is to use [Lein-Ring][1]. The more flexible way is to use the [reloaded workflow][2].

[1]: https://github.com/weavejester/lein-ring
[2]: http://thinkrelevance.com/blog/2013/06/04/clojure-workflow-reloaded

## Using Lein-Ring

The Lein-Ring plugin is the most straightforward way. To use it, first add it to your project file:

```clojure
:plugins [[lein-ring "0.8.11"]]
```

You then need to tell it where your main handler function is. You can do this by adding the following option map to your project file:

```clojure
:ring {:handler your.app/handler}
```

Once your project file is set up, you can use the following command to start a development server:

```bash
lein ring server
```

The server will automatically reload any modified files in your source directory.


## Using the reloaded workflow

The reloaded workflow uses **components** that can be started or stopped, arranged together into a **system**. During development, the system is started in a running REPL, and when source files change, the system is shut down, the source files reloaded, and the system started once more.