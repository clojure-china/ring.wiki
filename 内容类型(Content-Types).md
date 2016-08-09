你可以使用`wrap-content-type`中间件来在URI中添加一个基于文件扩展的`Content-Type`的header:

```clojure
(use 'ring.middleware.content-type)

(def app
  (wrap-content-type your-handler))
```

所以如果一个用户访问一个样式表:

    http://example.com/style/screen.css

然后content-type中间件将会添加下面的header:

    Content-Type: text/css

你可以看一下默认content type mappings在[ring-core/src/ring/util/mime_types.clj](https://github.com/ring-clojure/ring/blob/master/ring-core/src/ring/util/mime_type.clj).

你也可以添加自定义mime-types通过使用`:mime-types`选项:

```clojure
(use 'ring.middleware.content-type)

(def app
  (wrap-content-type
   your-handler
   {:mime-types {"foo" "text/x-foo"}}))
```