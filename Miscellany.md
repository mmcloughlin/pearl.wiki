## Testing Methods

Spin up a `chutney` test network

```
./chutney configure networks/basic
./chutney start networks/basic
```

Inspect it with `arm`:

```
arm -i 127.0.0.1:8000
```

Fetch the directory listing:

```
wget -O descriptors http://127.0.0.1:7000/tor/server/all
```

In the `basic-min` configuration we have the absolute minimum number of relays

```
$ grep 'router ' descriptors
router test002a 127.0.0.1 5002 0 7002
router test007r 127.0.0.1 5007 0 7007
router test006r 127.0.0.1 5006 0 7006
router test005r 127.0.0.1 5005 0 7005
router test004r 127.0.0.1 5004 0 7004
router test001a 127.0.0.1 5001 0 7001
router test003r 127.0.0.1 5003 0 7003
router test000a 127.0.0.1 5000 0 7000
```

Note the `r` suffix is the exit node. The others are authority relays. Here's
the configuration:

```python
# By default, Authorities are not configured as exits
Authority = Node(tag="a", authority=1, relay=1, torrc="authority.tmpl")
ExitRelay = Node(tag="r", relay=1, exit=1, torrc="relay.tmpl")
Client = Node(tag="c", torrc="client.tmpl")

# We need 8 authorities/relays/exits to ensure at least 2 get the guard flag
# in 0.2.6
NODES = Authority.getN(3) + ExitRelay.getN(5) + Client.getN(2)

ConfigureNodes(NODES)
```

We can use the [control
protocol](https://www.thesprawl.org/research/tor-control-protocol/) to
manually create circuits.

```
$ telnet localhost 8000
Trying ::1...
telnet: connect to address ::1: Connection refused
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
authenticate ""
250 OK
extendcircuit 0 test001a,test002a,test003r
250 EXTENDED 10
getinfo circuit-status
250+circuit-status=
1 BUILT $F3D946168B83590A7EB5C1705FBB818FD81C756A~test007r,$DA10BC6B54DA71F050F82CFC5CC58E1E10D5F79A~test005r,$5CEB6970CDFC27561D48B817D300ED48E5AB8166~test003r BUILD_FLAGS=NEED_CAPACITY PURPOSE=GENERAL TIME_CREATED=2017-10-05T20:37:41.847012
2 BUILT $5CEB6970CDFC27561D48B817D300ED48E5AB8166~test003r,$12452FA597608B38C9C6BA630FA84057C86C65BB~test006r,$6EC3F7DFDB218CB0EB150FC62B7A6F44007D0338~test002a BUILD_FLAGS=NEED_CAPACITY PURPOSE=GENERAL TIME_CREATED=2017-10-05T20:37:42.840478
3 BUILT $DA10BC6B54DA71F050F82CFC5CC58E1E10D5F79A~test005r,$F3D946168B83590A7EB5C1705FBB818FD81C756A~test007r,$12452FA597608B38C9C6BA630FA84057C86C65BB~test006r BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY,NEED_UPTIME PURPOSE=GENERAL TIME_CREATED=2017-10-05T20:37:43.841022
4 BUILT $12452FA597608B38C9C6BA630FA84057C86C65BB~test006r,$58FC21C98CEE1710C75957F767785CAEB1D76D53~test004r,$F3D946168B83590A7EB5C1705FBB818FD81C756A~test007r BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY,NEED_UPTIME PURPOSE=GENERAL TIME_CREATED=2017-10-05T20:37:44.840558
5 BUILT $6EC3F7DFDB218CB0EB150FC62B7A6F44007D0338~test002a,$58FC21C98CEE1710C75957F767785CAEB1D76D53~test004r,$5CEB6970CDFC27561D48B817D300ED48E5AB8166~test003r BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY,NEED_UPTIME PURPOSE=GENERAL TIME_CREATED=2017-10-05T20:37:45.840945
6 BUILT $58FC21C98CEE1710C75957F767785CAEB1D76D53~test004r,$DA10BC6B54DA71F050F82CFC5CC58E1E10D5F79A~test005r,$3519ED0711A8D8B70438ADCDC40D2C775753F30B~test000a BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY PURPOSE=TESTING TIME_CREATED=2017-10-05T20:37:47.081784
7 BUILT $12452FA597608B38C9C6BA630FA84057C86C65BB~test006r,$DA10BC6B54DA71F050F82CFC5CC58E1E10D5F79A~test005r,$3519ED0711A8D8B70438ADCDC40D2C775753F30B~test000a BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY PURPOSE=TESTING TIME_CREATED=2017-10-05T20:37:47.087237
8 BUILT $55C5970A2A87BF5E740CCA5058FA878206DE6ED6~test001a,$DA10BC6B54DA71F050F82CFC5CC58E1E10D5F79A~test005r,$3519ED0711A8D8B70438ADCDC40D2C775753F30B~test000a BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY PURPOSE=TESTING TIME_CREATED=2017-10-05T20:37:47.092560
9 BUILT $12452FA597608B38C9C6BA630FA84057C86C65BB~test006r,$58FC21C98CEE1710C75957F767785CAEB1D76D53~test004r,$3519ED0711A8D8B70438ADCDC40D2C775753F30B~test000a BUILD_FLAGS=IS_INTERNAL,NEED_CAPACITY PURPOSE=TESTING TIME_CREATED=2017-10-05T20:37:47.098829
10 BUILT $55C5970A2A87BF5E740CCA5058FA878206DE6ED6~test001a,$6EC3F7DFDB218CB0EB150FC62B7A6F44007D0338~test002a,$5CEB6970CDFC27561D48B817D300ED48E5AB8166~test003r PURPOSE=GENERAL TIME_CREATED=2017-10-05T20:39:05.753590
.
250 OK
```

Now if we start `pearl` we'll see it in the directory listing (if we pull it
again)

```bash
$ wget -O descriptors http://127.0.0.1:7000/tor/server/all
...
$ grep 'router ' descriptors
router pearl 127.0.0.1 9111 0 0
router test002a 127.0.0.1 5002 0 7002
router test007r 127.0.0.1 5007 0 7007
router test006r 127.0.0.1 5006 0 7006
router test005r 127.0.0.1 5005 0 7005
router test004r 127.0.0.1 5004 0 7004
router test001a 127.0.0.1 5001 0 7001
router test003r 127.0.0.1 5003 0 7003
router test000a 127.0.0.1 5000 0 7000
```

Now we can use the control protocol to test circuit creation. For example

```
extendcircuit 0 pearl,test002a,test003r
```

Internal tor logs can also be useful. Within chutney you'll find them under
`net/nodes`. For example try

```
grep pearl net/nodes/*/*.log
```

## Debug Logging in chutney

Edit the `common.i` torrc template:

https://github.com/torproject/chutney/blob/f19023554c6b400b6b3b665993ed788b872fa55b/torrc_templates/common.i#L55-L56

## Disabling NTor handshake

This is useful for forcing testing of the older TAP handshake.

The `UseNtorHandshake` configuration option was deprecated. But we can go back
to an older version. Compile from the `tor-0.2.8.7` tag of the repo.

For me this involved:

```bash
$ git checkout tor-0.2.8.7
$ # cleanup repository ...
$ ./configure --disable-asciidoc --with-openssl-dir=/usr/local/opt/openssl
$ make install
$ tor --version
Tor version 0.2.8.7 (git-263088633a63982a).
```

Now the use of ntor can be controlled with the `UseNTorHandshake` parameter.

https://github.com/torproject/tor/blob/tor-0.2.8.7/doc/tor.1.txt#L1457-L1465

## Inspecting and Verifying Certificates with OpenSSL CLI

To take a look at a DER encoded certificate

```bash
$ openssl x509 -inform DER -in AUTH -text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            61:61:5d:9c:d3:bf:d2:48
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN=www.p2is7lpywx.com
        Validity
            Not Before: May  9 00:39:19 2017 GMT
            Not After : Mar 11 00:39:19 2018 GMT
        Subject: CN=www.ph3bgzmiegpcry2lvf.net
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
            RSA Public Key: (2048 bit)
                Modulus (2048 bit):
                    00:ac:18:da:46:d6:fd:26:dd:a5:63:2c:14:c7:ec:
                    1b:07:d3:53:75:b1:69:fc:6e:df:ef:b4:fb:69:a8:
                    bd:9c:0a:b6:32:49:73:85:61:53:93:51:d2:64:53:
                    1e:94:6f:20:6e:90:aa:dc:11:42:ff:9b:92:90:f7:
                    c4:56:72:0f:3b:0b:97:c9:a9:30:e7:a3:b4:f8:0b:
                    49:af:e1:c7:68:ae:6d:57:ac:65:da:1d:40:d7:da:
                    f4:a7:6c:14:19:7a:3d:7a:50:78:26:ee:6d:12:e8:
                    50:95:c4:72:ae:cd:46:5b:d8:d6:8c:89:92:49:f2:
                    32:2a:bf:87:9b:34:33:bf:51:6e:b7:bc:0d:e8:24:
                    eb:d2:ab:56:8c:04:ed:9f:c5:f8:51:82:18:a4:93:
                    31:c9:78:0c:46:92:0b:dd:48:b0:fd:90:15:49:a2:
                    cd:ae:d1:0c:51:7c:5c:f3:9d:a8:30:18:49:01:95:
                    72:fa:35:1e:5f:20:88:b7:fd:88:eb:bb:93:72:64:
                    57:e2:ec:a9:b5:e2:98:4e:82:f9:c9:5d:46:93:41:
                    6e:9c:bf:83:45:4f:69:cc:42:69:77:59:89:fb:9a:
                    21:e1:b5:df:98:a9:1d:04:48:1e:f1:68:89:73:f0:
                    07:e4:84:40:73:bb:49:61:b6:6e:83:15:3d:73:c8:
                    c5:35
                Exponent: 65537 (0x10001)
    Signature Algorithm: sha256WithRSAEncryption
        8e:69:23:06:7e:06:9e:0f:b2:20:37:ee:27:b1:8a:70:8d:6d:
        3d:22:7a:54:b6:14:54:71:ed:35:23:8a:4b:83:a6:61:d1:ef:
        41:3b:77:45:72:55:4f:f0:94:a6:b1:1e:87:53:85:46:69:e4:
        2b:90:5e:09:7c:09:e9:0b:08:c0:7c:d5:9a:40:0f:d9:1e:47:
        ff:c7:23:78:48:f0:a0:d7:6d:a8:70:b7:f9:73:d7:e6:68:c1:
        d4:e6:8a:38:7a:8e:63:27:07:2f:41:28:65:d9:06:e7:f8:13:
        a5:6c:23:60:89:4f:d8:fb:cf:dd:35:fa:4d:19:c6:b9:df:54:
        64:a7
-----BEGIN CERTIFICATE-----
MIICRTCCAa6gAwIBAgIIYWFdnNO/0kgwDQYJKoZIhvcNAQELBQAwHTEbMBkGA1UE
AxMSd3d3LnAyaXM3bHB5d3guY29tMB4XDTE3MDUwOTAwMzkxOVoXDTE4MDMxMTAw
MzkxOVowJTEjMCEGA1UEAxMad3d3LnBoM2Jnem1pZWdwY3J5Mmx2Zi5uZXQwggEi
MA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCsGNpG1v0m3aVjLBTH7BsH01N1
sWn8bt/vtPtpqL2cCrYySXOFYVOTUdJkUx6UbyBukKrcEUL/m5KQ98RWcg87C5fJ
qTDno7T4C0mv4cdorm1XrGXaHUDX2vSnbBQZej16UHgm7m0S6FCVxHKuzUZb2NaM
iZJJ8jIqv4ebNDO/UW63vA3oJOvSq1aMBO2fxfhRghikkzHJeAxGkgvdSLD9kBVJ
os2u0QxRfFzznagwGEkBlXL6NR5fIIi3/Yjru5NyZFfi7Km14phOgvnJXUaTQW6c
v4NFT2nMQml3WYn7miHhtd+YqR0ESB7xaIlz8AfkhEBzu0lhtm6DFT1zyMU1AgMB
AAGjAjAAMA0GCSqGSIb3DQEBCwUAA4GBAI5pIwZ+Bp4PsiA37iexinCNbT0ielS2
FFRx7TUjikuDpmHR70E7d0VyVU/wlKaxHodThUZp5CuQXgl8CekLCMB81ZpAD9ke
R//HI3hI8KDXbahwt/lz1+ZowdTmijh6jmMnBy9BKGXZBuf4E6VsI2CJT9j7z901
+k0ZxrnfVGSn
-----END CERTIFICATE-----
```

Convert to PEM if necessary

```
openssl x509 -inform DER -in AUTH -out AUTH.pem
```

Verify signature

```bash
$ openssl verify -verbose -CAfile IDENTITY.pem AUTH.pem
AUTH.pem: OK
```

## Forking `crypto/tls`

Painful and will no doubt have unforseen consequences.

Advice from
[mordyovits/golang-crypto-tls](https://github.com/mordyovits/golang-crypto-tls).
Ran commands along the lines of:

```
cp -r $GOROOT/src/crypto/tls .
cp -r $GOROOT/src/crypto/internal/cipherhw tls
cp -r $GOROOT/src/internal/testenv tls
```

Then update import paths

```diff
diff --git a/tls/cipher_suites.go b/tls/cipher_suites.go
index beb0f19..89979ab 100644
--- a/tls/cipher_suites.go
+++ b/tls/cipher_suites.go
@@ -15,7 +15,7 @@ import (
 	"crypto/x509"
 	"hash"
 
-	"golang_org/x/crypto/chacha20poly1305"
+	"golang.org/x/crypto/chacha20poly1305"
 )
 
 // a keyAgreement implements the client and server side of a TLS key agreement
diff --git a/tls/common.go b/tls/common.go
index de833a9..c43def3 100644
--- a/tls/common.go
+++ b/tls/common.go
@@ -7,7 +7,6 @@ package tls
 import (
 	"container/list"
 	"crypto"
-	"crypto/internal/cipherhw"
 	"crypto/rand"
 	"crypto/sha512"
 	"crypto/x509"
@@ -19,6 +18,8 @@ import (
 	"strings"
 	"sync"
 	"time"
+
+	"github.com/mmcloughlin/pearl/tls/cipherhw"
 )
 
 const (
diff --git a/tls/key_agreement.go b/tls/key_agreement.go
index 1b27c04..ba41749 100644
--- a/tls/key_agreement.go
+++ b/tls/key_agreement.go
@@ -17,7 +17,7 @@ import (
 	"io"
 	"math/big"
 
-	"golang_org/x/crypto/curve25519"
+	"golang.org/x/crypto/curve25519"
 )
 
 var errClientKeyExchange = errors.New("tls: invalid ClientKeyExchange message")
diff --git a/tls/tls_test.go b/tls/tls_test.go
index 86812f0..9f8b521 100644
--- a/tls/tls_test.go
+++ b/tls/tls_test.go
@@ -9,7 +9,6 @@ import (
 	"crypto/x509"
 	"errors"
 	"fmt"
-	"internal/testenv"
 	"io"
 	"io/ioutil"
 	"math"
@@ -19,6 +18,8 @@ import (
 	"strings"
 	"testing"
 	"time"
+
+	"github.com/mmcloughlin/pearl/tls/testenv"
 )
 
 var rsaCertPEM = `-----BEGIN CERTIFICATE-----
```


