A handler is a function that turns a request map into a response map.

Here is an example:

```clojure
(defn example-handler [request]
  {:status 200
   :headers {"Content-Type" "text/plain"}
   :body (str "You visited " (:uri request))})
```