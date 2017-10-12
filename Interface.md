## External

Highest level `Node` object


```go
type Node interface {
  Serve(bind string)
  Connect(ctx context.Context, addr string) (Client, error)
}
```

The `Client` object supports

```go
type Client interface {
  CreateCircuit(ctx context.Context, addr TorAddr) (Circuit, error)
  Close() error
}
```

Now a `Circuit` can be used to create streams.

```go
type Circuit interface {
  Extend(ctx context.Context, TorAddr) error
  Stream(ctx context.Context) (Stream, error)
  Close()
}
```

and a `Stream` is a `net.Conn` at a minimum.

## Internal

Core `Link` interface for communicating via `Cell`s.

```go
// Link is a communication layer between two nodes.
type Link interface {
  ReadCell() (Cell, error)
  WriteCell(Cell) error
}
```
