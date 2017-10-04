## RSA Public Keys

The following are encodings of the same public key.

### PKCS#1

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

### PKIX

As performed by
[MarshalPKIXPublicKeyDER](https://github.com/mmcloughlin/openssl/blob/4fd73cb378d4081edddfc4c2bf76fe2d102ebc77/key.go#L255) or the OpenSSL method `i2d_RSA_PUBKEY_bio`.

```
$ xxd testdata/pkix_public_der
00000000: 3081 9f30 0d06 092a 8648 86f7 0d01 0101  0..0...*.H......
00000010: 0500 0381 8d00 3081 8902 8181 00a1 1066  ......0........f
00000020: bea5 c9c7 7a87 4d09 048b 0f1d 952e d398  ....z.M.........
00000030: 4e78 dc0e 4c36 166e 380c 80f5 acde e354  Nx..L6.n8......T
00000040: fa56 6931 82ac 45f8 f719 5672 c0ed 7e70  .Vi1..E...Vr..~p
00000050: fa5e 0e21 33b5 2d65 7c86 35ec b09f 1d08  .^.!3.-e|.5.....
00000060: 5162 b9e5 f280 c4a4 a057 f8e8 5596 e56f  Qb.......W..U..o
00000070: 9525 b81c 3cf1 4281 5312 9005 40ee 5bc6  .%..<.B.S...@.[.
00000080: 93b0 8ebe f07f c9b0 7eb3 4c31 d10b c1df  ........~.L1....
00000090: 0bd4 fd1b b9bb 712f a29c 3923 c902 0301  ......q/..9#....
000000a0: 0001                                     ..
```

Decoded ASN.1

```
$ openssl asn1parse -inform DER -in testdata/pkix_public_der
    0:d=0  hl=3 l= 159 cons: SEQUENCE
    3:d=1  hl=2 l=  13 cons: SEQUENCE
    5:d=2  hl=2 l=   9 prim: OBJECT            :rsaEncryption
   16:d=2  hl=2 l=   0 prim: NULL
   18:d=1  hl=3 l= 141 prim: BIT STRING
```

This is a more general format which can encapsulate multiple public key types.
The ASN.1 type is in Golang at

https://github.com/golang/go/blob/d8ff3d592088ef175222dbf69991887f0dd458d6/src/crypto/x509/x509.go#L34

### PEM

The PEM layer is simple: a wrapper around base64 encoded data. It allows for
easier display and transport of the underlying binary data.

```
$ cat testdata/pkcs1_public_pem
-----BEGIN RSA PUBLIC KEY-----
MIGJAoGBAPDIndZKNPNKZWOVl6XZBKDOcW/qC9gHh+/Vv6TXYfDmXvaoj+/7Jce5
NL9Dxd/amTB/QVGLwgM8901+mQ3X3sHc9vNqBRSkqNX9/JTq90R+dpmwNEZ6VebC
mq7iUKWjHng9OXyYvSf47BF/GxbpjySnFWUW7+spGFpUaujwTGa9AgMBAAE=
-----END RSA PUBLIC KEY-----
```

Note that this is the base64 encoded DER

```
$ base64 --wrap 64 testdata/pkcs1_public_der
MIGJAoGBAPDIndZKNPNKZWOVl6XZBKDOcW/qC9gHh+/Vv6TXYfDmXvaoj+/7Jce5
NL9Dxd/amTB/QVGLwgM8901+mQ3X3sHc9vNqBRSkqNX9/JTq90R+dpmwNEZ6VebC
mq7iUKWjHng9OXyYvSf47BF/GxbpjySnFWUW7+spGFpUaujwTGa9AgMBAAE=
```

## Certificates

We need to perform the same encoding as OpenSSL `i2d_X509_bio`. Example
VeriSign ceritificate.

```
$ xxd ~/Desktop/VeriSign.cer
00000000: 3082 04b9 3082 03a1 a003 0201 0202 1040  0...0..........@
00000010: 1ac4 6421 b313 2103 0ebb e412 1ac5 1d30  ..d!..!........0
00000020: 0d06 092a 8648 86f7 0d01 010b 0500 3081  ...*.H........0.
00000030: bd31 0b30 0906 0355 0406 1302 5553 3117  .1.0...U....US1.
00000040: 3015 0603 5504 0a13 0e56 6572 6953 6967  0...U....VeriSig
00000050: 6e2c 2049 6e63 2e31 1f30 1d06 0355 040b  n, Inc.1.0...U..
00000060: 1316 5665 7269 5369 676e 2054 7275 7374  ..VeriSign Trust
00000070: 204e 6574 776f 726b 313a 3038 0603 5504   Network1:08..U.
00000080: 0b13 3128 6329 2032 3030 3820 5665 7269  ..1(c) 2008 Veri
00000090: 5369 676e 2c20 496e 632e 202d 2046 6f72  Sign, Inc. - For
000000a0: 2061 7574 686f 7269 7a65 6420 7573 6520   authorized use
000000b0: 6f6e 6c79 3138 3036 0603 5504 0313 2f56  only1806..U.../V
000000c0: 6572 6953 6967 6e20 556e 6976 6572 7361  eriSign Universa
000000d0: 6c20 526f 6f74 2043 6572 7469 6669 6361  l Root Certifica
000000e0: 7469 6f6e 2041 7574 686f 7269 7479 301e  tion Authority0.
000000f0: 170d 3038 3034 3032 3030 3030 3030 5a17  ..080402000000Z.
00000100: 0d33 3731 3230 3132 3335 3935 395a 3081  .371201235959Z0.
00000110: bd31 0b30 0906 0355 0406 1302 5553 3117  .1.0...U....US1.
00000120: 3015 0603 5504 0a13 0e56 6572 6953 6967  0...U....VeriSig
00000130: 6e2c 2049 6e63 2e31 1f30 1d06 0355 040b  n, Inc.1.0...U..
00000140: 1316 5665 7269 5369 676e 2054 7275 7374  ..VeriSign Trust
00000150: 204e 6574 776f 726b 313a 3038 0603 5504   Network1:08..U.
00000160: 0b13 3128 6329 2032 3030 3820 5665 7269  ..1(c) 2008 Veri
00000170: 5369 676e 2c20 496e 632e 202d 2046 6f72  Sign, Inc. - For
00000180: 2061 7574 686f 7269 7a65 6420 7573 6520   authorized use
00000190: 6f6e 6c79 3138 3036 0603 5504 0313 2f56  only1806..U.../V
000001a0: 6572 6953 6967 6e20 556e 6976 6572 7361  eriSign Universa
000001b0: 6c20 526f 6f74 2043 6572 7469 6669 6361  l Root Certifica
000001c0: 7469 6f6e 2041 7574 686f 7269 7479 3082  tion Authority0.
000001d0: 0122 300d 0609 2a86 4886 f70d 0101 0105  ."0...*.H.......
000001e0: 0003 8201 0f00 3082 010a 0282 0101 00c7  ......0.........
000001f0: 6137 5eb1 0134 db62 d715 9bff 585a 8c23  a7^..4.b....XZ.#
00000200: 23d6 608e 91d7 9098 837a e658 1938 8cc5  #.`......z.X.8..
00000210: f6e5 6485 b4a2 71fb edbd b9da cd4d 00b4  ..d...q......M..
00000220: c82d 73a5 c769 7195 1f39 3cb2 4407 9ce8  .-s..iq..9<.D...
00000230: 0efa 4d4a c421 df29 618f 3222 6182 c587  ..MJ.!.)a.2"a...
00000240: 1f6e 8c7c 5f16 2051 44d1 704f 57ea e31c  .n.|_. QD.pOW...
00000250: e3cc 79ee 58d8 0ec2 b345 93c0 2ce7 9a17  ..y.X....E..,...
00000260: 2b7b 0037 7a41 3378 e133 e2f3 101a 7f87  +{.7zA3x.3......
00000270: 2cbe f6f5 f742 e2e5 bf87 6289 5f00 4bdf  ,....B....b._.K.
00000280: c5dd e475 4432 413a 1e71 6e69 cb0b 7546  ...uD2A:.qni..uF
00000290: 08d1 cad2 2b95 d0cf fbb9 406b 648c 574d  ....+.....@kd.WM
000002a0: fc13 1179 84ed 5e54 f634 9f08 01f3 1025  ...y..^T.4.....%
000002b0: 0617 4ada f11d 7a66 6b98 6066 a4d9 efd2  ..J...zfk.`f....
000002c0: 2e82 f1f0 ef09 ea44 c915 6ae2 036e 33d3  .......D..j..n3.
000002d0: ac9f 5500 c7f6 086a 94b9 5fdc e033 f184  ..U....j.._..3..
000002e0: 60f9 5b27 11b4 fc16 f2bb 566a 8025 8d02  `.['......Vj.%..
000002f0: 0301 0001 a381 b230 81af 300f 0603 551d  .......0..0...U.
00000300: 1301 01ff 0405 3003 0101 ff30 0e06 0355  ......0....0...U
00000310: 1d0f 0101 ff04 0403 0201 0630 6d06 082b  ...........0m..+
00000320: 0601 0505 0701 0c04 6130 5fa1 5da0 5b30  ........a0_.].[0
00000330: 5930 5730 5516 0969 6d61 6765 2f67 6966  Y0W0U..image/gif
00000340: 3021 301f 3007 0605 2b0e 0302 1a04 148f  0!0.0...+.......
00000350: e5d3 1a86 ac8d 8e6b c3cf 806a d448 182c  .......k...j.H.,
00000360: 7b19 2e30 2516 2368 7474 703a 2f2f 6c6f  {..0%.#http://lo
00000370: 676f 2e76 6572 6973 6967 6e2e 636f 6d2f  go.verisign.com/
00000380: 7673 6c6f 676f 2e67 6966 301d 0603 551d  vslogo.gif0...U.
00000390: 0e04 1604 14b6 77fa 6948 479f 5312 d5c2  ......w.iHG.S...
000003a0: ea07 3276 07d1 9707 1930 0d06 092a 8648  ..2v.....0...*.H
000003b0: 86f7 0d01 010b 0500 0382 0101 004a f8f8  .............J..
000003c0: b003 e62c 677b e494 7763 cc6e 4cf9 7d0e  ...,g{..wc.nL.}.
000003d0: 0ddc c8b9 35b9 704f 63fa 24fa 6c83 8c47  ....5.pOc.$.l..G
000003e0: 9d3b 63f3 9af9 7632 9591 b177 bcac 9abe  .;c...v2...w....
000003f0: b1e4 3121 c681 9556 5a0e b1c2 d4b1 a659  ..1!...VZ......Y
00000400: acf1 63cb b84c 1d59 904a ef90 1628 1f5a  ..c..L.Y.J...(.Z
00000410: ae10 fb81 5038 0c6c ccf1 3dc3 f563 e3b3  ....P8.l..=..c..
00000420: e321 c924 39e9 fd15 6646 f41b 11d0 4d73  .!.$9...fF....Ms
00000430: a37d 46f9 3ded a85f 62d4 f13f f8e0 7457  .}F.=.._b..?..tW
00000440: 2b18 9d81 b4c4 28da 9497 a570 ebac 1dbe  +.....(....p....
00000450: 0711 f0d5 dbdd e58c f0d5 32b0 83e6 57e2  ..........2...W.
00000460: 8fbf bea1 aabf 3d1d b5d4 38ea d7b0 5c3a  ......=...8...\:
00000470: 4f6a 3f8f c066 6c63 aae9 d9a4 16f4 81d1  Oj?..flc........
00000480: 9514 0e7d cd95 34d9 d28f 7073 817b 9c7e  ...}..4...ps.{.~
00000490: bd98 61d8 4587 9890 c5eb 8630 c635 bff0  ..a.E......0.5..
000004a0: ffc3 5588 834b ef05 9206 71f2 b898 93b7  ..U..K....q.....
000004b0: eccd 8261 f138 e64f 9798 2a5a 8d         ...a.8.O..*Z.
```

Decoding ASN.1

```
$ openssl asn1parse -inform DER -in ~/Desktop/VeriSign.cer
    0:d=0  hl=4 l=1209 cons: SEQUENCE
    4:d=1  hl=4 l= 929 cons: SEQUENCE
    8:d=2  hl=2 l=   3 cons: cont [ 0 ]
   10:d=3  hl=2 l=   1 prim: INTEGER           :02
   13:d=2  hl=2 l=  16 prim: INTEGER           :401AC46421B31321030EBBE4121AC51D
   31:d=2  hl=2 l=  13 cons: SEQUENCE
   33:d=3  hl=2 l=   9 prim: OBJECT            :sha256WithRSAEncryption
   44:d=3  hl=2 l=   0 prim: NULL
   46:d=2  hl=3 l= 189 cons: SEQUENCE
   49:d=3  hl=2 l=  11 cons: SET
   51:d=4  hl=2 l=   9 cons: SEQUENCE
   53:d=5  hl=2 l=   3 prim: OBJECT            :countryName
   58:d=5  hl=2 l=   2 prim: PRINTABLESTRING   :US
   62:d=3  hl=2 l=  23 cons: SET
   64:d=4  hl=2 l=  21 cons: SEQUENCE
   66:d=5  hl=2 l=   3 prim: OBJECT            :organizationName
   71:d=5  hl=2 l=  14 prim: PRINTABLESTRING   :VeriSign, Inc.
   87:d=3  hl=2 l=  31 cons: SET
   89:d=4  hl=2 l=  29 cons: SEQUENCE
   91:d=5  hl=2 l=   3 prim: OBJECT            :organizationalUnitName
   96:d=5  hl=2 l=  22 prim: PRINTABLESTRING   :VeriSign Trust Network
  120:d=3  hl=2 l=  58 cons: SET
  122:d=4  hl=2 l=  56 cons: SEQUENCE
  124:d=5  hl=2 l=   3 prim: OBJECT            :organizationalUnitName
  129:d=5  hl=2 l=  49 prim: PRINTABLESTRING   :(c) 2008 VeriSign, Inc. - For authorized use only
  180:d=3  hl=2 l=  56 cons: SET
  182:d=4  hl=2 l=  54 cons: SEQUENCE
  184:d=5  hl=2 l=   3 prim: OBJECT            :commonName
  189:d=5  hl=2 l=  47 prim: PRINTABLESTRING   :VeriSign Universal Root Certification Authority
  238:d=2  hl=2 l=  30 cons: SEQUENCE
  240:d=3  hl=2 l=  13 prim: UTCTIME           :080402000000Z
  255:d=3  hl=2 l=  13 prim: UTCTIME           :371201235959Z
  270:d=2  hl=3 l= 189 cons: SEQUENCE
  273:d=3  hl=2 l=  11 cons: SET
  275:d=4  hl=2 l=   9 cons: SEQUENCE
  277:d=5  hl=2 l=   3 prim: OBJECT            :countryName
  282:d=5  hl=2 l=   2 prim: PRINTABLESTRING   :US
  286:d=3  hl=2 l=  23 cons: SET
  288:d=4  hl=2 l=  21 cons: SEQUENCE
  290:d=5  hl=2 l=   3 prim: OBJECT            :organizationName
  295:d=5  hl=2 l=  14 prim: PRINTABLESTRING   :VeriSign, Inc.
  311:d=3  hl=2 l=  31 cons: SET
  313:d=4  hl=2 l=  29 cons: SEQUENCE
  315:d=5  hl=2 l=   3 prim: OBJECT            :organizationalUnitName
  320:d=5  hl=2 l=  22 prim: PRINTABLESTRING   :VeriSign Trust Network
  344:d=3  hl=2 l=  58 cons: SET
  346:d=4  hl=2 l=  56 cons: SEQUENCE
  348:d=5  hl=2 l=   3 prim: OBJECT            :organizationalUnitName
  353:d=5  hl=2 l=  49 prim: PRINTABLESTRING   :(c) 2008 VeriSign, Inc. - For authorized use only
  404:d=3  hl=2 l=  56 cons: SET
  406:d=4  hl=2 l=  54 cons: SEQUENCE
  408:d=5  hl=2 l=   3 prim: OBJECT            :commonName
  413:d=5  hl=2 l=  47 prim: PRINTABLESTRING   :VeriSign Universal Root Certification Authority
  462:d=2  hl=4 l= 290 cons: SEQUENCE
  466:d=3  hl=2 l=  13 cons: SEQUENCE
  468:d=4  hl=2 l=   9 prim: OBJECT            :rsaEncryption
  479:d=4  hl=2 l=   0 prim: NULL
  481:d=3  hl=4 l= 271 prim: BIT STRING
  756:d=2  hl=3 l= 178 cons: cont [ 3 ]
  759:d=3  hl=3 l= 175 cons: SEQUENCE
  762:d=4  hl=2 l=  15 cons: SEQUENCE
  764:d=5  hl=2 l=   3 prim: OBJECT            :X509v3 Basic Constraints
  769:d=5  hl=2 l=   1 prim: BOOLEAN           :255
  772:d=5  hl=2 l=   5 prim: OCTET STRING      [HEX DUMP]:30030101FF
  779:d=4  hl=2 l=  14 cons: SEQUENCE
  781:d=5  hl=2 l=   3 prim: OBJECT            :X509v3 Key Usage
  786:d=5  hl=2 l=   1 prim: BOOLEAN           :255
  789:d=5  hl=2 l=   4 prim: OCTET STRING      [HEX DUMP]:03020106
  795:d=4  hl=2 l= 109 cons: SEQUENCE
  797:d=5  hl=2 l=   8 prim: OBJECT            :1.3.6.1.5.5.7.1.12
  807:d=5  hl=2 l=  97 prim: OCTET STRING      [HEX DUMP]:305FA15DA05B3059305730551609696D6167652F6769663021301F300706052B0E03021A04148FE5D31A86AC8D8E6BC3CF806AD448182C7B192E30251623687474703A2F2F6C6F676F2E766572697369676E2E636F6D2F76736C6F676F2E676966
  906:d=4  hl=2 l=  29 cons: SEQUENCE
  908:d=5  hl=2 l=   3 prim: OBJECT            :X509v3 Subject Key Identifier
  913:d=5  hl=2 l=  22 prim: OCTET STRING      [HEX DUMP]:0414B677FA6948479F5312D5C2EA07327607D1970719
  937:d=1  hl=2 l=  13 cons: SEQUENCE
  939:d=2  hl=2 l=   9 prim: OBJECT            :sha256WithRSAEncryption
  950:d=2  hl=2 l=   0 prim: NULL
  952:d=1  hl=4 l= 257 prim: BIT STRING
```

In Go the correct way to get encoded DER certificate is with

* [x509.CreateCertificate](https://golang.org/pkg/crypto/x509/#CreateCertificate)
* [generate_cert.go](https://golang.org/src/crypto/tls/generate_cert.go)
