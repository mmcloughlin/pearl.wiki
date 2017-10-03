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
in the wild? https://github.com/mmcloughlin/torciphers

From a sample of 137 relays we got the following counts for accepted TLS 1.2
suites

```
     36 TLS_DHE_RSA_WITH_3DES_EDE_CBC_SHA
     36 TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA
    136 TLS_DHE_RSA_WITH_AES_128_CBC_SHA256
    137 TLS_DHE_RSA_WITH_AES_128_CBC_SHA
    137 TLS_DHE_RSA_WITH_AES_128_GCM_SHA256
    137 TLS_DHE_RSA_WITH_AES_256_CBC_SHA
    137 TLS_DHE_RSA_WITH_AES_256_CBC_SHA256
    137 TLS_DHE_RSA_WITH_AES_256_GCM_SHA384
    137 TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA
    137 TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256
    137 TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
    137 TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA
    137 TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384
    137 TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

For TLS 1.1

```
     36 TLS_DHE_RSA_WITH_3DES_EDE_CBC_SHA
     36 TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA
    135 TLS_DHE_RSA_WITH_AES_256_CBC_SHA
    135 TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA
    136 TLS_DHE_RSA_WITH_AES_128_CBC_SHA
    136 TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA
```

And TLS 1.0

```
     35 TLS_DHE_RSA_WITH_3DES_EDE_CBC_SHA
     36 TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA
    135 TLS_DHE_RSA_WITH_AES_128_CBC_SHA
    136 TLS_DHE_RSA_WITH_AES_256_CBC_SHA
    136 TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA
    136 TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA
```

Accepted cipher lists from CTor

https://github.com/torproject/tor/blob/d0cae9fbc55ff2552c15a64b0930249f7092395e/src/common/ciphers.inc
https://github.com/torproject/tor/blob/d0cae9fbc55ff2552c15a64b0930249f7092395e/src/common/tortls.c

## Standard Library

Versions supported by `crypto/tls` https://golang.org/pkg/crypto/tls/#pkg-constants

```go
const (
        TLS_RSA_WITH_RC4_128_SHA                uint16 = 0x0005
        TLS_RSA_WITH_3DES_EDE_CBC_SHA           uint16 = 0x000a
        TLS_RSA_WITH_AES_128_CBC_SHA            uint16 = 0x002f
        TLS_RSA_WITH_AES_256_CBC_SHA            uint16 = 0x0035
        TLS_RSA_WITH_AES_128_CBC_SHA256         uint16 = 0x003c
        TLS_RSA_WITH_AES_128_GCM_SHA256         uint16 = 0x009c
        TLS_RSA_WITH_AES_256_GCM_SHA384         uint16 = 0x009d
        TLS_ECDHE_ECDSA_WITH_RC4_128_SHA        uint16 = 0xc007
        TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA    uint16 = 0xc009
        TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA    uint16 = 0xc00a
        TLS_ECDHE_RSA_WITH_RC4_128_SHA          uint16 = 0xc011
        TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA     uint16 = 0xc012
        TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA      uint16 = 0xc013
        TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA      uint16 = 0xc014
        TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256 uint16 = 0xc023
        TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256   uint16 = 0xc027
        TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256   uint16 = 0xc02f
        TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 uint16 = 0xc02b
        TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384   uint16 = 0xc030
        TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 uint16 = 0xc02c
        TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305    uint16 = 0xcca8
        TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305  uint16 = 0xcca9

        // TLS_FALLBACK_SCSV isn't a standard cipher suite but an indicator
        // that the client is doing version fallback. See
        // https://tools.ietf.org/html/rfc7507.
        TLS_FALLBACK_SCSV uint16 = 0x5600
)
```

Therefore we should find common ground with the majority of tor relays

* `TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA`
* `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA`
* `TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA`
* `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`
* `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256`
* `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`

## Alternative Crypto Libraries

* https://github.com/mordyovits/golang-crypto-tls: fork of `crypto/tls`
  including older cipher suites
* https://github.com/zmap/zcrypto
