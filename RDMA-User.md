`vgwrdma` is a `versitygw`-based service that exposes a standard S3 API and
accelerates PUT/GET object bodies with RDMA. It supports NVIDIA's cuObject
protocol and the ROCm hipObject RC v2 protocol, which transfer object data
through RDMA instead of the normal HTTP body. The NVIDIA cuObject path uses a
cuObject-aware client, such as NVIDIA's `libcuobjclient` SDK or this repo's
`cuobjclient` package, to register a GPU or host memory buffer and send an RDMA
descriptor token in a normal S3 request. The hipObject RC v2 path uses a
prepare/ready/cancel control flow and RDMA staging resources. In both paths,
the gateway transfers object data directly through RDMA, so object bytes do
not traverse the HTTP connection.

## Choose a setup path

`vgwrdma` provides two independent RDMA data planes. Start with the section
that matches the client protocol; the two sets of configuration are not
interchangeable.

| Client protocol | Gateway enablement | Setup section |
|---|---|---|
| NVIDIA CUDA cuObject or the host-memory `cuobjtest` client | `--rdma-ip` | [CUDA/cuObject (DC)](#cudacuobject-dc) |
| ROCm hipObject RC v2 client | `--rdma-rc-enable` | [hipObject RC v2](#hipobject-rc-v2) |

Both paths need an RDMA-capable NIC on the gateway and client connected by a
RoCE or InfiniBand fabric. Validation has used a Mellanox ConnectX-6 100G NIC
over RoCE. The paths can be enabled together, but configuring one does not
configure the other.

## CUDA/cuObject (DC)

Choose this path for NVIDIA cuObject clients, including the GPU and
host-memory `cuobjtest` clients in this repository. `--rdma-ip` enables the
cuObject data plane and opens a separate DC RDMA listener; it is not used by
hipObject RC v2.

### Prerequisites

- The gateway RDMA NIC must be reachable at `--rdma-ip`; `--rdma-port` is the
  separate DC listener port, not the normal S3 `--port`.
- GPU clients require an NVIDIA GPU and `nvidia-peermem` so the NIC can access
  GPU memory. The host-memory client (`cuobjclient_host`) instead registers
  ordinary host RAM and does not require CUDA or a GPU.
- The gateway `--rdma-dc-key` must match `VGWRDMA_DC_KEY` for the host-memory
  client. Change the default (`0xffeeddcc`) in production.
- RDMA memory registration is subject to the process locked-memory limit. Set
  a sufficient `RLIMIT_MEMLOCK` for the gateway service and each RDMA client;
  a systemd unit can use `LimitMEMLOCK=infinity`. The gateway default buffer
  pool registers `4GiB` (`1GiB` x `4`) up front, so either raise the limit or
  reduce `--pool-buf-size` and `--pool-buf-count`. GPU clients also need
  `nvidia-peermem` loaded before registering GPU memory.

### Validated and community-tested software environments

| Status | Role | OS/Kernel | RDMA/software stack |
|---|---|---|---|
| Validated | Client | Rocky Linux 9, kernel `5.14.0-687.15.1.el9_8.x86_64` (required for `nvidia-peermem` compatibility) | `doca-ofed-3.4.0-085000.x86_64` + `libcuobjclient-13-3-1.2.0.68-1.x86_64` |
| Validated | Server | Rocky Linux 9, kernel `5.14.0-687.17.1.el9_8.x86_64` | `cuobjserver-2.0.0`, `libcuobjserver-2.0.0`, and `libcuobjserver-devel-2.0.0` |
| Community-tested | Build | Ubuntu 24.04 LTS and 26.04 | `vgwrdma`, GPU `cuobjtest`, and host-memory `cuobjtest` builds were reported working. Install the CUDA Toolkit rather than only the CUDA Runtime when building on 24.04. |
| Community-tested | Host-memory cuObject transfer | Ubuntu 24.04 LTS and 26.04 | RDMA PUT/GET was reported working. GPU-memory RDMA was not confirmed. |

Both sides connected via Mellanox Technologies MT28908 Family [ConnectX-6],
100G, RDMA over Converged Ethernet (RoCE).

The Ubuntu results are community testing, not GPU cuObject qualification. One
environment consistently used `4MiB` objects and reported intermittent errors
with larger transfers, so validate GPU topology, driver/peer-memory support,
locked-memory limits, and target transfer sizes on the intended hardware. See
[S3/RDMA on Ubuntu OS discussion #2283](https://github.com/versity/versitygw/discussions/2283)
for the reported environment and observations.

The specific kernel build on the client matters: `nvidia-peermem` (needed for
the NIC to RDMA directly into GPU memory) was only compatible with the pinned
`5.14.0-687.15.1.el9_8.x86_64` kernel at the time of validation — newer or
older Rocky 9 kernel builds are not guaranteed to work with the installed
NVIDIA driver/peermem module without re-validation. The doca-ofed RDMA stack
was also required for the GPUdirect support on the client.

### Building

```
# gateway binary (requires libcuobjserver 2.0.0 + headers)
make vgwrdma

# example client, GPU-backed (requires CUDA + libcuobjclient)
make cuobjtest-gpu

# example client, host-memory only (requires libibverbs + mlx5, no GPU/CUDA)
make cuobjtest-host
```

Docker-based builders that bundle the required toolchains are available as
`make vgwrdma-docker`, `make cuobjtest-gpu-docker`, and
`make cuobjtest-host-docker` (see `build/vgwrdma-builder`,
`build/cuobjtest-gpu-builder`, `build/cuobjtest-host-builder`).

The server-side CUDA/cuObject dependency is version **2.0.0**. Install the
matching packages `cuobjserver-2.0.0`, `libcuobjserver-2.0.0`, and
`libcuobjserver-devel-2.0.0`; mixing the old 1.x library or headers with the
current wrapper is unsupported.

### Running the gateway

```
./vgwrdma \
  --rdma-ip 192.168.100.10 --rdma-port 19100 \
  --access admin --secret <secret> \
  posix /path/to/storage
```

`--rdma-ip` enables the cuObject data plane, the
`cubackend.CuServer` wrapper, and cuObject header parsing on the S3 listener.
Key cuObject/DC flags:

- `--rdma-port` (default `19100`) — RDMA listener port.
- `--pool-buf-size` / `--pool-buf-count` (default `1GiB` × `4`) — size and
  count of the pre-registered RDMA buffer pool; bounds how much host memory
  is pinned up front and the largest single RDMA transfer (also capped by
  `rdma.MaxTransferSize`, 1 GiB).
- `--rdma-dc-key`, `--rdma-num-dcis`, `--rdma-cq-depth`, `--rdma-retry-count`
  — RDMA DC connection tunables; see `rdma.RDMATunables` for the full set and
  library defaults.

For environment-based deployment, use these equivalents:

| Flag | Environment variable |
|---|---|
| `--rdma-ip` | `VGW_RDMA_IP` |
| `--rdma-port` | `VGW_RDMA_PORT` |
| `--pool-buf-size` | `VGW_POOL_BUF_SIZE` |
| `--pool-buf-count` | `VGW_POOL_BUF_COUNT` |
| `--rdma-dc-key` | `VGW_RDMA_DC_KEY` |
| `--rdma-num-dcis` | `VGW_RDMA_NUM_DCIS` |
| `--rdma-cq-depth` | `VGW_RDMA_CQ_DEPTH` |
| `--rdma-retry-count` | `VGW_RDMA_RETRY_COUNT` |

### cuobjtest example client

`cuobjtest` is a benchmark/validation client built on the `cuobjclient` SDK.
It uploads a buffer of random data, downloads it back, and verifies a CRC32
checksum, reporting per-iteration and aggregate throughput.

```
./cuobjtest -endpoint http://<gateway-rdma-host>:7070 \
  -bucket cuobjtest -key obj -size 256MiB -n 5 \
  -access admin -secret <secret>
```

Useful flags:

- `-size` — transfer size per iteration (e.g. `4MiB`, `256MiB`, `1GiB`),
  capped by `cuobjclient.MaxTransferSize` (1 GiB).
- `-n` — number of iterations to benchmark.
- `-put-only` / `-get-only` — restrict the run to one direction (`-get-only`
  assumes the object already exists from a prior PUT).
- `-std-s3` — bypass the cuObject RDMA transfer and issue plain S3 PUT/GET
  requests (data in the HTTP body) against the same endpoint.

Which RDMA path is exercised depends on how the binary was built:

- `make cuobjtest-gpu` (default) links the real NVIDIA `libcuobjclient` and
  allocates CUDA device memory for the transfer buffer — this is the GPU
  Direct RDMA path and requires a CUDA-capable GPU plus `nvidia-peermem`.
- `make cuobjtest-host` builds with the `cuobjclient_host` tag, using
  `rdma/hostclient` instead: a pure libibverbs/mlx5 implementation that
  registers ordinary host memory and needs no GPU or CUDA runtime. Useful for
  validating the RDMA fabric/gateway path from a machine without a GPU.
  Configured via environment variables: `VGWRDMA_RDMA_DEV`,
  `VGWRDMA_RDMA_PORT`, `VGWRDMA_GID_INDEX`, `VGWRDMA_DC_KEY`.

The printed `mode=` line in the benchmark header indicates which path is
active (`real-cuda-cuobject-token`, `host-memory-cuobject-token`, or
`standard-s3` when `-std-s3` is set).

### Finding the host-mode RDMA environment variables

`VGWRDMA_RDMA_DEV`/`VGWRDMA_RDMA_PORT`/`VGWRDMA_GID_INDEX` default to "first
device", port `1`, and "first non-link-local GID". Those defaults frequently
pick the wrong device or GID table entry on multi-NIC or RoCE hosts, causing
RDMA operations to fail (e.g. `IBV_WC_RETRY_EXC_ERR` completion errors on the
gateway when the client's GID doesn't match the fabric it's actually
reachable on). Determine the correct values explicitly instead of relying on
the defaults:

1. **`VGWRDMA_RDMA_DEV`** — list the RDMA devices on the box and pick the one
   whose port is `PORT_ACTIVE` and physically connected to the fabric used by
   `--rdma-ip` on the gateway:

   ```
   ibv_devices                 # lists device names, e.g. mlx5_0, mlx5_1
   ibv_devinfo | grep -E "hca_id|state|link_layer"
   ```

   `state: PORT_ACTIVE` confirms the link is up; `link_layer: Ethernet` means
   RoCE (vs. `InfiniBand`). If a host has multiple HCAs, match the device to
   the interface on the same subnet as the gateway's `--rdma-ip`
   (`ip addr` / `rdma link` can map `mlx5_*` names to network interfaces).

2. **`VGWRDMA_RDMA_PORT`** — the HCA port number (not the S3/TCP port). Most
   NICs expose this as physical port `1`; dual-port cards may need `2`. Check
   with `ibv_devinfo -d <dev>`, which lists `port: 1`, `port: 2`, etc. — use
   the one showing `state: PORT_ACTIVE`.

3. **`VGWRDMA_GID_INDEX`** — run `ibv_devinfo -v -d <dev>` (or
   `show_gids <dev>` if available) and find the GID entry that matches:
   - the RoCE version the fabric/switch actually uses — `RoCE v2` unless the
     network is specifically configured for `RoCE v1`.
   - the same IPv4 subnet/VLAN as the gateway's `--rdma-ip`.

   ```
   show_gids mlx5_0
   # DEV     PORT    INDEX   GID                                     IPv4            VER     DEV
   # mlx5_0  1       0       fe80:0000:...                                           v1      enp202s0np0
   # mlx5_0  1       1       fe80:0000:...                                           v2      enp202s0np0
   # mlx5_0  1       3       0000:0000:0000:0000:0000:ffff:ac15:0012 192.168.100.10  v2      enp202s0np0
   ```

   Pick the `v2` row (RoCEv2) whose `IPv4` column matches the address you
   expect the client to be reachable on — that row's `INDEX` is
   `VGWRDMA_GID_INDEX`. The auto-selected "first non-link-local GID" default
   does not distinguish RoCE v1 from v2 or match against the gateway's
   subnet, so on hosts with more than one non-link-local GID entry it can
   pick the wrong one; setting it explicitly avoids that.

4. **`VGWRDMA_DC_KEY`** — must match the gateway's `--rdma-dc-key` (default
   `0xffeeddcc`); only needs to be set if the gateway was started with a
   non-default key.

## hipObject RC v2

Choose this path for the ROCm hipObject RC v2 client. It uses the normal S3
listener for its authenticated control routes and separate RC queue pairs for
data transfer. It does not start the cuObject DC listener, does not require
`--rdma-ip`, and does not use CUDA/cuObject pool or DC options.

### Device and GID selection

Select the gateway HCA explicitly on multi-NIC systems. `--rc-device` takes
precedence over `--rc-gid-hint`; use the hint only when selecting by a dotted
GID prefix is preferable. `--rc-gid-index` selects the GID table entry on the
chosen device. All three have environment-variable equivalents.

| Flag | Environment variable | Purpose |
|---|---|---|
| `--rc-device` | `VGW_RC_DEVICE` | Verbs device name, for example `mlx5_0` |
| `--rc-gid-index` | `VGW_RC_GID_INDEX` | GID table index; default `0` |
| `--rc-gid-hint` | `VGW_RC_GID_HINT` | Dotted GID prefix when no device name is supplied |

For RoCE, inspect the selected HCA with `ibv_devinfo -v -d <device>` or
`show_gids <device>` and choose the GID index for the correct network and RoCE
version. In a typical table, a link-local GID is index `0` and the IPv4-mapped
RoCE v2 entry may be a later index such as `3`; do not assume index `0` is
usable for a routed RoCE fabric.

The RC server currently uses physical HCA port `1`; there is no RC HCA-port
option. `--rdma-port` configures only the cuObject DC listener and does not
select an HCA port for hipObject RC v2.

### Running the gateway

```
./vgwrdma \
  --rdma-rc-enable \
  --rc-device mlx5_0 --rc-gid-index 3 \
  --admin-port :7071 \
  --access admin --secret <secret> \
  posix /path/to/storage
```

`--rdma-rc-enable` enables the hipobj-rc-v2 data plane independently of
`--rdma-ip`. It exposes the signed `/.hipobj-rc/prepare`,
`/.hipobj-rc/ready`, and `/.hipobj-rc/cancel` control routes on the normal S3
listener. It does not use `--rdma-port`, the cuObject buffer pool, or the
cuObject DC tunables.

The corresponding client-side implementation is maintained in the
[ROCm hipObject repository](https://github.com/ROCm/hipObject). Use that
project for the client setup and integration that drives the v2
`PREPARE`/`READY`/`CANCEL` interaction documented here.

You can enable the cuObject/DC and hipObject RC v2 paths together by specifying
both `--rdma-ip` and `--rdma-rc-enable`. At least one must be selected for a
gateway backend command; otherwise `vgwrdma` exits with `either --rdma-ip or
--rdma-rc-enable is required`.

#### RC v2 resource limits

The global limits bound the entire process. The per-principal limits prevent
one authenticated access key from consuming all RC capacity.

| Flag | Environment variable | Default | Purpose |
|---|---|---:|---|
| `--rdma-rc-max-sessions` | `VGW_RDMA_RC_MAX_SESSIONS` | 1024 | Maximum concurrent v2 sessions |
| `--rdma-rc-max-user-sessions` | `VGW_RDMA_RC_MAX_USER_SESSIONS` | 64 | Concurrent sessions per principal |
| `--rdma-rc-max-staging-bytes` | `VGW_RDMA_RC_MAX_STAGING_BYTES` | 4294967296 (4 GiB) | Total staging-buffer budget |
| `--rdma-rc-max-user-staging-bytes` | `VGW_RDMA_RC_MAX_USER_STAGING_BYTES` | 1073741824 (1 GiB) | Staging-buffer budget per principal |
| `--rdma-rc-max-qps` | `VGW_RDMA_RC_MAX_QPS` | 1024 | Total queue-pair limit |
| `--rdma-rc-max-user-qps` | `VGW_RDMA_RC_MAX_USER_QPS` | 16 | Queue-pair limit per principal |
| `--rdma-rc-max-ready-slots` | `VGW_RDMA_RC_MAX_READY_SLOTS` | 64 | Concurrent READY transfers |
| `--rdma-rc-prep-timeout-ms` | `VGW_RDMA_RC_PREP_TIMEOUT_MS` | 100000 | Time a prepared session may wait for READY |
| `--rdma-rc-exec-timeout-ms` | `VGW_RDMA_RC_EXEC_TIMEOUT_MS` | 30000 | Maximum READY transfer time |

All session, queue-pair, and READY-slot counts must be between `1` and
`4294967295`. Both staging-byte budgets must be positive. The PREPARE and
READY timeouts must be between `1` and `86400000` milliseconds (24 hours).
These values are validated when hipObject RC v2 is enabled.

A request that exceeds an admission limit receives HTTP 429 with
`RdmaResourceLimit`. An expired session is removed automatically. Set budgets
from the memory available for staging, expected transfer concurrency, and the
number of mutually untrusted principals rather than raising every limit
together.

### Operations and live sessions

See [RDMA Operations](./RDMA-Operations) for RC v2 access logging, metrics,
event notifications, native diagnostics, and the live-session admin endpoint.

For protocol background and compatibility guidance, see [S3 RDMA](./S3-RDMA).
