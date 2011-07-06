Ring is composed of functions and maps.

### Request and response

Maps are used to represent the HTTP request and response. Additional keys can be added to these maps by using middleware.

* [[Request keys]]
* [[Response keys]]

### Handlers

Handlers are functions that take a request map as their argument, and return a response map.

    request --> handler --> response

Your web application will be represented as a handler function.

Here is an example of a handler that returns a text response containing the client's hostname or IP address:

```clojure
(defn what-is-my-address [request]
  {:status  200
   :headers {"Content-Type" "text/plain"}
   :body    (:remote-addr request)})
```

### Middleware

Middleware are [[higher-order|http://en.wikipedia.org/wiki/Higher-order_function]] functions that take a handler as their first argument, and return a new handler.

Much of Ring's core library is based around middleware, and much of the power of Ring can be attributed to its middleware design.

* [[Standard middleware]]
* [[Middleware patterns]]

### Adapters

Adapters connect a handler to a HTTP server, allowing a user to access your web application via a browser.

The first argument of an adapter is the handler. The second argument is a map of options.

Here is an example of the commonly used Jetty adapter:

```clojure
(use 'ring.adapter.jetty)
(run-jetty what-is-my-address {:port 8080})
```