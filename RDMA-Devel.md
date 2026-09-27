## Components

- `cmd/vgwrdma`: the gateway binary. Adds `--rdma-*` flags on top of the
  standard `versitygw` flags. `--rdma-ip` wires the cuObject decorator;
  `--rdma-rc-enable` starts the independent hipobj-rc-v2 session server and
  mounts its control routes.
- `cubackend`: `CuServer`, a `backend.Backend` decorator. Delegates every S3
  operation to the wrapped backend except `PutObject`/`GetObject`, which use
  RDMA transfers when the request carries a cuObject descriptor.
- `cumiddleware`: Fiber middleware that parses the cuObject RDMA headers
  (`X-Amz-Rdma-Token`, or the legacy 3-header scheme used by this repo's own
  test tooling) and stashes the descriptor/size/remote address on the
  request context for `cubackend` to pick up.
- `rdma`: cgo bindings to `libcuobjserver` 2.0.0 for the cuObject DC data
  plane, plus RC v2 support packages. RDMA builds only on `linux/amd64` with
  cgo; stubs on other platforms let the rest of the tree build.
- `rdma/rcserver`: Go bindings and lifecycle management for the in-tree
  hipobj-rc-v2 native session server.
- `rdma/rcroutes`: authenticated `PREPARE`, `READY`, and `CANCEL` routes,
  authorization, backend staging/commit, operational publication, and the
  live-session admin snapshot.
- `rdma/bufferpool`: a fixed pool of pre-allocated, pre-registered RDMA
  buffers so `CuServer` doesn't pay allocation/registration cost per request.
- `cuwrapper`: small C++ shims (`cuobjserver_wrapper`, `cuobjclient_wrapper`,
  `rdma_host_client_wrapper`) that present a plain C ABI over the vendor C++
  libraries so cgo can link against them.
- `cuobjclient`: Go client SDK used by `cuobjtest`. Has two implementations
  selected by build tag: a CUDA/GPU-backed one (`session_linux.go`, default)
  using the real NVIDIA `libcuobjclient`, and a host-memory-only one
  (`session_host_linux.go`, `cuobjclient_host` build tag) using
  `rdma/hostclient` for RDMA-capable machines with no GPU.
- `cmd/cuobjtest`: example/benchmark client, see below.

## cuObject and hipObject RC v2 architecture

The two modes share the gateway, IAM service, backend, and operational sinks,
but not their wire protocol or resource controls.

### cuObject

`--rdma-ip` wraps the backend with `cubackend.CuServer`. `cumiddleware`
extracts the descriptor from the S3 request, and the wrapper calls NVIDIA
`libcuobjserver` to transfer through the DC listener on `--rdma-port`. The
current build requires matching `cuobjserver-2.0.0`,
`libcuobjserver-2.0.0`, and `libcuobjserver-devel-2.0.0` packages.

### hipobj RC v2

`--rdma-rc-enable` creates `rcserver.RCSvc` and mounts three SigV4-authenticated
routes on the S3 listener:

1. `POST /.hipobj-rc/prepare` validates and authorizes the logical GET/PUT,
   allocates a session, and stages GET data.
2. `POST /.hipobj-rc/ready` re-authenticates and re-authorizes the same
   principal, accepts the client QP/MR details, and runs the transfer.
3. `POST /.hipobj-rc/cancel` lets the owning principal tear down a prepared
   session.

The RC server owns session, QP/CQ/MR, timeout, and reaping lifetimes. The
backend remains on the Go side: PREPARE reads a GET into staging, while PUT
completion publishes staged data to the backend. The hipObject RC v2 mode does
not depend on `--rdma-ip`, `cubackend.CuServer`, the cuObject buffer pool, or
the DC listener.
The matching client-side implementation lives in
[ROCm hipObject](https://github.com/ROCm/hipObject); consult that repository
when developing or debugging the client half of the protocol.

`rdma/rcroutes` tracks each accepted logical operation until the native
terminal callback. It publishes exactly one normalized result to the standard
access logger and metrics manager, and emits the object-created event for a
committed PUT. Publication is drained before the sinks and backend close.
Pre-session authentication/header failures are bounded separately so a
blocked sink cannot create an unbounded shutdown backlog.

When the admin server is configured, `GET /rc-sessions` calls
`RCSvc.SessionsSnapshot` and renders each session's ID, operation, target,
state, reap status, age, and staging bytes. The route uses the same SigV4 and
admin-role checks as other admin routes and exists only while v2 is enabled.
See [RDMA Operations](./RDMA-Operations) for the external behavior.

See the [User Guide](./RDMA-User#hipobj-rc-v2) for all resource-limit flags
and defaults.

## cuobjclient (Go client SDK)

The SDK lives in `cuobjclient/` and exposes a small session-based API:

- `NewSession(size int) (*Session, error)`
- `(*Session).Upload(base *s3.Client, bucket, key string, src []byte) error`
- `(*Session).Download(base *s3.Client, bucket, key string, dst []byte) error`
- `(*Session).Close()`

### Platform/build behavior

- Default GPU build (`session_linux.go`):
  - build tags: `linux && amd64 && cgo && !cuobjclient_host`
  - uses NVIDIA `libcuobjclient` and CUDA memory registration
- Host-memory build (`session_host_linux.go`):
  - build tags: `linux && amd64 && cgo && cuobjclient_host`
  - no GPU dependency; uses `rdma/hostclient`
- Unsupported platform stub (`session_stub.go`):
  - selected when not `linux/amd64/cgo`
  - returns explicit "only supported on linux/amd64 with cgo" errors

Maximum transfer size is `1 << 30` bytes (1 GiB), defined in
`cuobjclient/limits.go`.

### Session lifecycle and constraints

1. Create one session for a fixed transfer size.
2. Reuse that session across multiple sequential transfers.
3. Each `Upload`/`Download` buffer length must exactly match session size.
4. Session methods are not goroutine-safe; do not call methods concurrently on
   the same session.
5. Call `Close()` to release GPU/host RDMA resources.

### What Upload/Download do under the hood

Implementation is shared in `cuobjclient/transport.go`:

- SDK sends a zero-byte `PutObject`/`GetObject` request.
- It injects cuObject headers (`X-Amz-Rdma-*`) through Smithy build middleware
  so headers are included in SigV4 signed headers.
- Actual payload transfer happens via RDMA, not HTTP body streaming.
- SDK validates gateway response headers:
  - `X-Amz-Rdma-Reply` (offload success)
  - `X-Amz-Rdma-Bytes-Transferred` (must match expected size)
- If these headers are missing or mismatched, SDK returns an error rather than
  silently treating the transfer as success.

### Host-memory mode environment variables

When built with `-tags cuobjclient_host`, `NewSession` reads:

- `VGWRDMA_RDMA_DEV` (default: first device)
- `VGWRDMA_RDMA_PORT` (default: `1`)
- `VGWRDMA_GID_INDEX` (default: auto-select first non-link-local GID)
- `VGWRDMA_DC_KEY` (default: `0xffeeddcc` via `hostclient.DefaultDCKey`)

### Minimal SDK usage sketch

```go
sess, err := cuobjclient.NewSession(size)
if err != nil {
    return err
}
defer sess.Close()

putBuf := make([]byte, size)
getBuf := make([]byte, size)

if err := sess.Upload(s3Client, bucket, key, putBuf); err != nil {
    return err
}
if err := sess.Download(s3Client, bucket, key, getBuf); err != nil {
    return err
}
```

## cuobjtest (SDK example utility)

For a full, runnable reference using this SDK, see `cmd/cuobjtest/main.go`.

`cuobjtest` demonstrates:

- creating a normal AWS SDK v2 S3 client (`UsePathStyle: true`)
- creating and reusing one `cuobjclient.Session`
- PUT/GET data-path benchmarking with per-iteration latency + GB/s
- checksum verification for round-trip correctness
- baseline comparison mode with standard S3 only (`-std-s3`)

Example run:

```bash
make cuobjtest-gpu-docker

./cuobjtest \
  -access <access-key> \
  -secret <secret-key> \
  -endpoint http://<gw-host>:7070 \
  -bucket cuobjtest
```

If you are validating SDK integration in a new client, `cuobjtest` is the best
starting point for expected control flow and error handling.
