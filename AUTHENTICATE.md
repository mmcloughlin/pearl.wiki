## Method AUTH0001: RSA-SHA256-TLSSecret

https://github.com/torproject/torspec/blob/8aaa36d1a062b20ca263b6ac613b77a3ba1eb113/tor-spec.txt#L746-L774

```
       TYPE: The characters "AUTH0001" [8 octets]
       CID: A SHA256 hash of the initiator's RSA1024 identity key [32 octets]
       SID: A SHA256 hash of the responder's RSA1024 identity key [32 octets]
       SLOG: A SHA256 hash of all bytes sent from the responder to the
         initiator as part of the negotiation up to and including the
         AUTH_CHALLENGE cell; that is, the VERSIONS cell, the CERTS cell,
         the AUTH_CHALLENGE cell, and any padding cells.  [32 octets]
       CLOG: A SHA256 hash of all bytes sent from the initiator to the
         responder as part of the negotiation so far; that is, the
         VERSIONS cell and the CERTS cell and any padding cells. [32
         octets]
       SCERT: A SHA256 hash of the responder's TLS link certificate. [32
         octets]
       TLSSECRETS: A SHA256 HMAC, using the TLS master secret as the
         secret key, of the following:
           - client_random, as sent in the TLS Client Hello
           - server_random, as sent in the TLS Server Hello
           - the NUL terminated ASCII string:
             "Tor V3 handshake TLS cross-certification"
          [32 octets]
       RAND: A 24 byte value, randomly chosen by the initiator.  (In an
         imitation of SSL3's gmt_unix_time field, older versions of Tor
         sent an 8-byte timestamp as the first 8 bytes of this field;
         new implementations should not do that.) [24 octets]
       SIG: A signature of a SHA256 hash of all the previous fields
         using the initiator's "Authenticate" key as presented.  (As
         always in Tor, we use OAEP-MGF1 padding; see tor-spec.txt
         section 0.3.)
          [variable length]
```

Requirements:

* Initiator's RSA1024 identity key (CERTS cell)
* Responder's RSA1024 identity key (we have this)
* Hash of bytes sent from responder to initiator until `AUTH_CHALLENGE`
* Hash of bytes sent from initiator to responder until `CERTS`
* Responder's TLS link certificate
* For TLSSECRETS (no easy access from `crypto/tls`):
  - TLS master secret
  - client random from TLS hello
  - server random from TLS hello
* Initiator's authenticate key (CERTS cell)

(Note TvdW/gotor seems to [skip this part](https://github.com/TvdW/gotor/blob/eee85183f0dae7c618f0906bbe80e4d0f376179d/onionconnection.go#L246-L247).)

## Hashing: `CLOG` and `SLOG`

Construction and verification of `AUTHENTICATE` cells requires SHA-256 hashes
of inbound and outbound traffic.

Note that conveniently, the [`hash.Hash`](https://golang.org/pkg/hash/#Hash)
interface includes `io.Writer`.

* On the reader side the [`io.TeeReader`](https://golang.org/pkg/io/#TeeReader)
  interface looks useful to tee traffic out to a hash.
* On the writer side, we could use
  [`io.MultiWriter`](https://golang.org/pkg/io/#MultiWriter).
