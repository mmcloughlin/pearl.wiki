## Specification

Must support `TLS_DHE_RSA_WITH_AES_128_CBC_SHA` in particular.

```
   All implementations MUST support the SSLv3 ciphersuite
   "TLS_DHE_RSA_WITH_AES_128_CBC_SHA" if it is available. They SHOULD
   support better ciphersuites if available.
```

"Fixed Cipher Suite List".

```
   If the client sends the Fixed Ciphersuite List, the responder MUST NOT
   select any ciphersuite besides TLS_DHE_RSA_WITH_AES_256_CBC_SHA,
   TLS_DHE_RSA_WITH_AES_128_CBC_SHA, and SSL_DHE_RSA_WITH_3DES_EDE_CBC_SHA:
   such ciphers might not actually be supported by the client.
```

Therefore if we wish to comply here we must support at least one of

* `TLS_DHE_RSA_WITH_AES_256_CBC_SHA`
* `TLS_DHE_RSA_WITH_AES_128_CBC_SHA`
* `SSL_DHE_RSA_WITH_3DES_EDE_CBC_SHA`

We need a library that allows inspection of the ClientHello packet. This has
been possible in some form since Go 1.8.

## Real World

These are the technical requirements, but

```
   If the client sends a v2+ ClientHello with a list of ciphers other then
   the Fixed Ciphersuite List, the responder can trust that the client
   supports every cipher advertised in that list, so long as that ciphersuite
   is also supported by OpenSSL 1.0.1.
```

Therefore relays can send whatever list they want. What's actually out there
in the wild?

## Alternative Crypto Libraries

* https://github.com/mordyovits/golang-crypto-tls: fork of `crypto/tls`
  including older cipher suites
* https://github.com/zmap/zcrypto
