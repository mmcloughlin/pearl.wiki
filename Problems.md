* Access to TLS internals (master secret, random values from server/client
  hello) for `AUTHENTICATE` verification. Required forking `crypto/tls`.
  Perhaps this could be incorporated upstream at some point?
* Adding a `Clone()` method to `sha1` package required another standard library fork
