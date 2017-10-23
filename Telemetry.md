## Metrics

* **Connections:** add, close, current
* **Circuits:** create, destroy, current
* **Bandwidth:** inbound, outbound
* **Cells:** counts of each type, inbound and outbound
* **Runtime:** number of goroutines, memory stats

## Libraries

### Logging

* https://github.com/uber-go/zap
* https://github.com/inconshreveable/log15

### Tracing

* https://github.com/jaegertracing/jaeger
* https://github.com/sourcegraph/appdash
* https://github.com/spacemonkeygo/monkit

### Metrics

* https://github.com/uber-go/tally
* https://github.com/armon/go-metrics
* https://golang.org/pkg/expvar/

There are an unbelieveable number of wrappers and helpers:

* https://godoc.org/github.com/jaegertracing/jaeger-lib/metrics
* https://github.com/go-kit/kit/tree/master/metrics
* https://godoc.org/github.com/go-kit/kit/metrics/provider
* https://github.com/jaegertracing/jaeger/tree/master/pkg/metrics (cli
  builders)
