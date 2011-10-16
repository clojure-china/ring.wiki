To add cookie support to your Ring handler, you'll need to wrap it in the `wrap-cookies` middleware:

```clojure
(use 'ring.middleware.cookies)
(def app
  (wrap-cookies your-handler))
```

This adds the `:cookies` key to the request map.