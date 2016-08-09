当一个源文件被修改后能够在开发中使用后,需要重新加载命名空间.[ring-devel](https://github.com/ring-clojure/ring/tree/master/ring-devel)库为此提供了中间件.

```clojure
(ns myapp
  (:require
   [compojure.core :refer [GET defroutes]]
   [ring.middleware.reload :refer [wrap-reload]]))

(defroutes app
  (GET "/" [] "hello world"))

(def reloadable-app
  (wrap-reload app))
```
