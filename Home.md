Welcome to the pearl wiki.

## Spec

Working from the [torspec](https://gitweb.torproject.org/torspec.git):

* [Tor Protocol Specification](https://gitweb.torproject.org/torspec.git/tree/tor-spec.txt)
* [Tor directory protocol](https://gitweb.torproject.org/torspec.git/tree/dir-spec.txt)

## Resources

Somebody wrote a whole relay before:

* [blog post](https://tvdw.eu/blog/2015/01/24/implementing-a-tor-relay-from-scratch/)
* [code](https://github.com/tvdw/gotor)

Setting up test TOR networks:

* [chutney](https://gitweb.torproject.org/chutney.git/tree/README)
* [private tor network](https://github.com/antitree/private-tor-network)

Alternative Golang SSL libraries:

* https://github.com/spacemonkeygo/openssl
* [ztls](https://github.com/zmap/zgrab/tree/master/ztools/ztls)

Network metrics and status:

* [metrics](https://metrics.torproject.org)
* [consensus-health](https://consensus-health.torproject.org)
* [all server descriptors (from tor26)](http://86.59.21.38/tor/server/all)
* [consensus (from tor26)](http://86.59.21.38/tor/status-vote/current/consensus)

## Concurrency

* [Design Question: Channel Closing](https://groups.google.com/forum/#!msg/golang-nuts/pZwdYRGxCIk/qpbHxRRPJdUJ)
* [Close Channels Gracefully in Golang](http://www.tapirgames.com/blog/golang-channel-closing)
* [Go channels are bad and you should feel bad](http://www.jtolds.com/writing/2016/03/go-channels-are-bad-and-you-should-feel-bad/)
* [Select on `sync.Cond`](https://github.com/golang/go/issues/16620)
* [Channels as alternative to `sync.Cond`](https://github.com/golang/go/issues/21165)
* Buffers with `sync.Cond`: [`syscall/net_nacl.go`](https://github.com/golang/go/blob/a93bc1d26e70cf471ad8f7580333213c67b85313/src/syscall/net_nacl.go#L254-L257), [`x/crypto/ssh/buffer.go`](https://github.com/golang/crypto/blob/2509b142fb2b797aa7587dad548f113b2c0f20ce/ssh/buffer.go)
* Reimplementation of `io.Pipe`: [CL 65330](https://go-review.googlesource.com/c/go/+/65330) and [result](https://github.com/golang/go/blob/b52b77cb953430b76242724394bb66e79fda9f10/src/io/pipe.go)
* [`net.Pipe`](https://github.com/golang/go/blob/b52b77cb953430b76242724394bb66e79fda9f10/src/net/pipe.go)

## Etymology

[Pearl onion](https://en.wikipedia.org/wiki/Pearl_onion)

