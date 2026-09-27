versitygw ships an optional RDMA-accelerated gateway binary, `vgwrdma`, that exposes the same S3 API as the standard gateway but moves object data over an RDMA fabric instead of through the HTTP body. The target workload is lower latency and higher throughput for large object transfers in HPC, AI/ML, and data-intensive workloads where the client and storage server are connected by a high-speed RDMA fabric such as RoCE or InfiniBand.

## Key concepts

### RDMA (Remote Direct Memory Access)
RDMA lets a NIC transfer data directly between the memory of two machines without involving the CPU or the OS kernel on either end. Eliminating the kernel networking stack removes the per-byte copy overhead and interrupt latency that cap ordinary TCP/IP throughput. RDMA fabrics (InfiniBand, RoCE) routinely sustain very high performance per port.

### GPUDirect Storage
NVIDIA GPUDirect Storage (GDS) extends RDMA to GPU memory. Normally, data read from a storage device must first land in host (CPU) memory and then be copied to the GPU. With GDS, the NIC DMA-engines data directly into GPU DRAM, eliminating the host memory staging copy. This is the key enabler for applications that load training datasets or inference inputs straight into the GPU.

### NVIDIA cuObject and hipobj RC v2
`vgwrdma` supports two RDMA protocols:

| Data plane | Enablement | Control flow | Server implementation |
|---|---|---|---|
| cuObject | `--rdma-ip <address>` | A cuObject descriptor is carried on the normal S3 PUT/GET request. The server opens a separate DC RDMA listener on `--rdma-port`. | NVIDIA `libcuobjserver` **2.0.0** |
| hipobj-rc-v2 | `--rdma-rc-enable` | The client uses authenticated `PREPARE`, `READY`, and `CANCEL` requests under `/.hipobj-rc/` on the normal S3 listener. The transfer uses RC queue pairs managed by the in-tree session server. | versitygw RC session server plus libibverbs/mlx5 |

The modes are independent. Enable either one or both; `--rdma-ip` configures
the NVIDIA CUDA-compatible cuObject path, while `--rdma-rc-enable` configures
the AMD ROCm-compatible hipObject RC v2 path. hipObject RC v2 does not start
the cuObject `--rdma-port` listener. Both paths authenticate and authorize the
logical S3 operation and then move the object bytes outside the HTTP body.
Standard S3 clients continue to use the HTTP data path.

The cuObject path is NVIDIA's descriptor-token protocol. A cuObject-aware
client registers a GPU (or host) memory buffer, encodes the registration as a
token, and includes it in a standard S3 request header. The gateway implements
the server side through the vendor `libcuobjserver` library.

The v2 path is a two-phase session protocol. `PREPARE` authorizes the target
and creates a bounded server session, `READY` supplies the client memory
registration and executes the transfer, and `CANCEL` tears down an abandoned
session. Every phase is SigV4-authenticated; `READY` and `CANCEL` must use the
same principal that created the session. The client-side implementation and
protocol integration are available in the
[ROCm hipObject repository](https://github.com/ROCm/hipObject).

## Configuration paths

Configure the gateway according to the client protocol, rather than combining
the options by default:

* **NVIDIA CUDA cuObject or host-memory cuObject:** enable the DC data plane
	with `--rdma-ip`. Its settings include `--rdma-port`, `--rdma-dc-key`,
	`--rdma-num-dcis`, `--rdma-cq-depth`, `--rdma-retry-count`, and the
	registered buffer-pool options. These settings do not configure hipObject.
* **ROCm hipObject RC v2:** enable the RC data plane with `--rdma-rc-enable`.
	Select the gateway HCA with `--rc-device` (`VGW_RC_DEVICE`) and its GID
	table entry with `--rc-gid-index` (`VGW_RC_GID_INDEX`). An optional
	`--rc-gid-hint` (`VGW_RC_GID_HINT`) chooses by dotted GID prefix only when
	no explicit device is supplied. These settings do not start the cuObject DC
	listener or configure CUDA/cuObject.

The modes can run together when a deployment needs both client protocols. See
[RDMA User Guide](./RDMA-User) for complete, separate setup instructions and
resource-limit configuration.

## Client hardware compatibility

The client must have an RDMA-capable NIC and a compatible RDMA fabric. The
requirements depend on the selected data plane:

| Client path | Hardware and software requirements |
|---|---|
| NVIDIA cuObject with GPU memory | An NVIDIA GPU and an NVIDIA GPUDirect Storage (GDS)-supported platform, including a compatible NVIDIA GPU, RDMA NIC, driver, and CUDA/GDS software stack. Check NVIDIA's [GPUDirect Storage documentation](https://docs.nvidia.com/gpudirect-storage/) for the current supported GPU and platform matrix. |
| vgwrdma cuObject host-memory mode | No GPU or CUDA runtime is required. Build the client with the `cuobjclient_host` tag; it uses ordinary host memory with `libibverbs` and `mlx5`. |
| hipobj-rc-v2 | An AMD Instinct GPU (MI200 or MI300 series) for GPU transfers, a Broadcom Thor-2 or AMD Pensando Pollara 400 NIC, and an RoCEv2-capable fabric configured for PFC/ECN. Use the [ROCm hipObject repository](https://github.com/ROCm/hipObject) for the current client requirements. |

The gateway also needs an RDMA-capable NIC reachable by the client. Host-only
cuObject mode removes the GPU requirement from the client, but it does not
remove the RDMA NIC or fabric requirement. The hipobj-rc-v2 GPU requirements
apply to GPU transfers; confirm the hipObject client documentation for its
latest compatibility notes.

## When to use `vgwrdma`

| Scenario | Benefit |
|---|---|
| AI/ML training data loading from object storage | Direct GPU memory ingestion; eliminates host-memory copy |
| HPC checkpoint and restart | High-bandwidth, low-latency bulk transfer to/from GPU or host buffers |
| Large-object streaming on a RoCE/IB fabric | Near line-rate throughput limited by the NIC, not the CPU |
| Standard S3 workloads on RDMA-connected nodes | `vgwrdma` falls back to normal HTTP for non-RDMA clients; nothing changes for those clients |

The RDMA path is only activated when the client sends a cuObject descriptor header. Clients that do not pass RDMA descriptors communicate through the normal HTTP body unchanged, so `vgwrdma` can serve a mixed cluster without reconfiguration.

## How it fits into versitygw

`vgwrdma` is built from the same codebase as the standard `versitygw` binary
and supports the same storage backends. The cuObject path wraps the selected
backend with `cubackend.CuServer`. The hipObject RC v2 path mounts its control
routes on the S3 server and manages staging buffers, queue pairs, session
ownership, timeouts, and transfer completion separately. Both currently
accelerate logical `PutObject` and `GetObject` operations.

Completed v2 transfers are published into the normal operational services as
logical `PutObject`/`GetObject` activity rather than as control-route traffic:

* access logs include the bucket, object, outcome, and transferred byte count;
* request metrics use the normal `PutObject`/`GetObject` action and bucket tag;
* a committed v2 PUT emits the configured object-created event.

The publication occurs once per session, including sessions that fail or
expire. Authentication and validation failures that happen before a session
exists are also reported. See [RDMA Operations](./RDMA-Operations).

When v2 and `--admin-port` are both enabled, the signed
`GET /rc-sessions` admin endpoint returns a point-in-time snapshot of live RC
sessions. It is intended for diagnosis and capacity planning; it is not a
historical transfer log.

## Architecture
The RDMA enabled gateway is designed to add an S3 RDMA service in front of any existing storage system. The RDMA transfers happen between client and `vgwrdma` memory. The gateway service accesses data in the backend storage system through the standard implementation for that system. This means that it is more likely to benefit client systems that bottleneck on CPU memory copy data transfers. Overall performance is still primarily determined by backend storage system capability.

## Host-memory path (no GPU required)
A host-memory build (`cuobjclient_host` tag) uses ordinary libibverbs to register host RAM instead of GPU memory. This is useful for benchmarking the gateway and RDMA fabric on machines without a GPU, and for any workload that wants high-throughput object transfers without GPU involvement.

## Further reading

* [User Guide](./RDMA-User) — hardware requirements, building, running the gateway, and the `cuobjtest` benchmark client
* [Developer Docs](./RDMA-Devel) — package layout, internal architecture, and how to extend or integrate the RDMA path
* [ROCm hipObject](https://github.com/ROCm/hipObject) — client-side implementation of the hipobj-rc-v2 protocol
* [NVIDIA cuObject: Accelerated CUDA libraries for Object Storage](https://docs.nvidia.com/gpudirect-storage/cuobject/index.html)