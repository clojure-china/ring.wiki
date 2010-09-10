### Standard Keys

These are the standard keys that should be in the response map returned by your handler.

* `:status` -The HTTP status code, must be greater than or equal to 100. *(Required, Integer)*
* `:headers` - A Clojure map of HTTP header names to header values. These values may
  be either Strings, in which case one name/value header will be sent in the HTTP response,
  or a seq of Strings, in which case a name/value header will be  sent for each such String
  value. *(Required, IPersistentMap)*
* `:body` - A representation of the response body, if a response body is appropriate for 
  the response's status code. The respond body is handled according to its type:
  - *String* - Contents are sent to the client as-is.
  - *ISeq* - Each element of the seq is sent to the client as a string.
  - *File* - Contents at the specified location are sent to the client. The server may 
    use an optimized method to send the file if such a method is available.
  - *InputStream* -  Contents are consumed from the stream and sent to the client.
    When the stream is exhausted, it is closed.