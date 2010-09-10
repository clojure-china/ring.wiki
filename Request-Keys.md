### Standard Keys

These are the standard keys added to all Ring requests.

* `:server-port` - The port on which the request is being handled. *(Required, Integer)*
* `:server-name` - The resolved server name, or the server IP address. *(Required, String)*
* `:remote-addr` - The IP address of the client or the last proxy that sent the request. *(Required, String)*
* `:uri` - The request URI. Must start with "/". *(Required, String)*
* `:query-string` - The query string, if present. *(Optional, String)*
* `:scheme` - The transport protocol, must be one of `:http` or `:https`. *(Required, Keyword)*
* `:request-method` - The HTTP request method, must be one of `:get`, `:head`, `:options`, `:put`, `:post`, or `:delete`. *(Required, Keyword)*
* `:content-type` - The MIME type of the request body, if known. *(Optional, String)*
* `:content-length` - The number of bytes in the request body, if known. *(Optional, Integer)*  
* `:character-encoding` - The name of the character encoding used in the request body, if known. *(Optional, String)*
* `:headers` - A Clojure map of downcased header name Strings to corresponding header value Strings. *(Required, IPersistentMap)*
* `:body` - An InputStream for the request body, if present. *(Optional, InputStream)*

### Parameters

These keys are added by the middleware function [[ring.middleware.params/wrap-params|http://mmcgrana.github.com/ring/middleware.params-api.html#ring.middleware.params/wrap-params]]

Note that parameter names are stored as Strings, not keywords.

* `:query-params` - A map of url-encoded parameters parsed from the request query string.
* `:form-params` - A map of url-encoded parameters parsed from the request body.<br />
  The body is only parsed if the content type is set to `application/x-www-form-urlencoded`.
* `:params` - A merged map of all parameter types.