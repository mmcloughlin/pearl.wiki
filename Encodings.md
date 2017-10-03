The following are encodings of the same public key.

## PKCS#1

As performed by
[MarshalPKCS1PublicKeyDER](https://github.com/mmcloughlin/openssl/blob/4fd73cb378d4081edddfc4c2bf76fe2d102ebc77/key.go#L291)
or the OpenSSL method `i2d_RSAPublicKey_bio`.

```
$ xxd testdata/pkcs1_public_der
00000000: 3081 8902 8181 00a1 1066 bea5 c9c7 7a87  0........f....z.
00000010: 4d09 048b 0f1d 952e d398 4e78 dc0e 4c36  M.........Nx..L6
00000020: 166e 380c 80f5 acde e354 fa56 6931 82ac  .n8......T.Vi1..
00000030: 45f8 f719 5672 c0ed 7e70 fa5e 0e21 33b5  E...Vr..~p.^.!3.
00000040: 2d65 7c86 35ec b09f 1d08 5162 b9e5 f280  -e|.5.....Qb....
00000050: c4a4 a057 f8e8 5596 e56f 9525 b81c 3cf1  ...W..U..o.%..<.
00000060: 4281 5312 9005 40ee 5bc6 93b0 8ebe f07f  B.S...@.[.......
00000070: c9b0 7eb3 4c31 d10b c1df 0bd4 fd1b b9bb  ..~.L1..........
00000080: 712f a29c 3923 c902 0301 0001            q/..9#......
```

The decoded ASN.1

```
$ openssl asn1parse -inform DER -in testdata/pkcs1_public_der
    0:d=0  hl=3 l= 137 cons: SEQUENCE
    3:d=1  hl=3 l= 129 prim: INTEGER           :A11066BEA5C9C77A874D09048B0F1D952ED3984E78DC0E4C36166E380C80F5ACDEE354FA56693182AC45F8F7195672C0ED7E70FA5E0E2133B52D657C8635ECB09F1D085162B9E5F280C4A4A057F8E85596E56F9525B81C3CF142815312900540EE5BC693B08EBEF07FC9B07EB34C31D10BC1DF0BD4FD1BB9BB712FA29C3923C9
  135:d=1  hl=2 l=   3 prim: INTEGER           :010001
```

See [RFC 8017](https://tools.ietf.org/html/rfc8017#appendix-A) for the ASN.1
type. The `crypto/x509` package also has a [private struct for this
structure](https://github.com/golang/go/blob/d8ff3d592088ef175222dbf69991887f0dd458d6/src/crypto/x509/pkcs1.go#L39).
