## Components

- `cmd/vgwrdma` — the gateway binary. Adds `--rdma-*` flags on top of the
  standard `versitygw` flags and wires `cubackend.CuServer` in front of the
  chosen storage backend when `--rdma-ip` is set.
- `cubackend` — `CuServer`, a `backend.Backend` decorator. Delegates every S3
  operation to the wrapped backend except `PutObject`/`GetObject`, which use
  RDMA transfers when the request carries a cuObject descriptor.
- `cumiddleware` — Fiber middleware that parses the cuObject RDMA headers
  (`X-Amz-Rdma-Token`, or the legacy 3-header scheme used by this repo's own
  test tooling) and stashes the descriptor/size/remote address on the
  request context for `cubackend` to pick up.
- `rdma` — cgo bindings to `libcuobjserver` (the vendor library implementing
  the RDMA DC protocol server side). Builds only on `linux/amd64` with cgo;
  a stub implementation on other platforms lets the rest of the tree build.
- `rdma/bufferpool` — a fixed pool of pre-allocated, pre-registered RDMA
  buffers so `CuServer` doesn't pay allocation/registration cost per request.
- `cuwrapper` — small C++ shims (`cuobjserver_wrapper`, `cuobjclient_wrapper`,
  `rdma_host_client_wrapper`) that present a plain C ABI over the vendor C++
  libraries so cgo can link against them.
- `cuobjclient` — Go client SDK used by `cuobjtest`. Has two implementations
  selected by build tag: a CUDA/GPU-backed one (`session_linux.go`, default)
  using the real NVIDIA `libcuobjclient`, and a host-memory-only one
  (`session_host_linux.go`, `cuobjclient_host` build tag) using
  `rdma/hostclient` for RDMA-capable machines with no GPU.
- `cmd/cuobjtest` — example/benchmark client, see below.
