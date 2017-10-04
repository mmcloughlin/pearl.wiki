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


