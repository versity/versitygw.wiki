The POSIX backend maps S3 buckets, objects, and multipart uploads directly
onto directories and files in a local or mounted filesystem.

## Filesystem compatibility

The default POSIX metadata storage uses extended attributes, so the filesystem
must support xattrs unless `--sidecar` or `--nometa` is configured. With
`--sidecar`, metadata is stored in a separate directory; with `--nometa`,
metadata storage is disabled. See [Metadata](./POSIX-metadata) for details.

The gateway process needs read, write, rename, link, attribute, and directory
traversal permissions for the operations clients are allowed to perform.
Capabilities such as cross-host locking, `O_TMPFILE`, `copy_file_range`, and
`O_DIRECT` depend on the kernel, filesystem, and mount options.

## Command

```
versitygw [global options] posix [command options]
```

## Gateway root

The first positional argument after the POSIX options is required and becomes
the gateway root:

```bash
versitygw --access "$ROOT_ACCESS_KEY_ID" --secret "$ROOT_SECRET_ACCESS_KEY" \
  posix [options] /mnt/datastore/gateway1
```

The root may be a filesystem mount point or a subdirectory, but it must
already exist, be a directory, and be accessible to the gateway process.
Every top-level directory below it is exposed as a bucket.

The CLI POSIX backend changes the process working directory to the resolved
gateway root during startup. Use absolute paths for `--sidecar`,
`--versioning-dir`, access-log files, certificates, and other file-based
options. This avoids resolving a path against a different directory than
expected after backend initialization.

## Option summary

| Option | Default | Purpose |
|---|---|---|
| `--chuid` | Disabled | Set ownership of newly created paths from the IAM account UID |
| `--chgid` | Disabled | Set ownership of newly created paths from the IAM account GID |
| `--bucketlinks` | Disabled | Include top-level symlinks to directories as buckets |
| `--allow-outside-symlinks` | Disabled | Allow object paths through symlinks outside their bucket |
| `--versioning-dir` | Disabled | Store non-current object versions in a shadow namespace |
| `--dir-perms` | `0755` | Permission bits requested for newly created directories |
| `--file-perms` | `0644` | Permission bits applied to newly created object and part files |
| `--sidecar` | Disabled | Store metadata in a separate directory tree |
| `--nometa` | Disabled | Discard metadata instead of using xattrs |
| `--concurrency` | `5000` | Limit concurrent POSIX backend actions |
| `--io-buffer-size` | `1048576` | Size pooled buffered-I/O allocations |
| `--disableotmp` | Disabled | Force named temporary upload files |
| `--inherit-default-acl` | Disabled | Inherit directory default POSIX ACLs on new objects |
| `--fsync` | Disabled | Flush newly published objects to stable storage before acknowledging writes |
| `--exclude-dirs` | Empty | Hide and reserve directory names at every depth |
| `--disable-copy-file-range` | Disabled | Force userspace multipart assembly copies |
| `--object-lock-mode` | `flock` | Select conditional-publish locking |
| `--disable-object-lock-file` | Disabled | Deprecated alias selecting local publish locks |
| `--enable-odirect` | Disabled | Request best-effort direct object-data I/O |
| `--default-etag` | Empty | Supply an ETag for files without stored metadata |
| `--data-integrity-etag` | Disabled | Use checksum-derived rather than MD5-compatible ETags |

### File ownership

***
```
   --chuid     chown newly created files and directories to client account UID (default: false) [$VGW_CHOWN_UID]
   --chgid     chgrp newly created files and directories to client account GID (default: false) [$VGW_CHOWN_GID]
```
When multi-tenant accounts include UID and GID, these settings will enable setting the directory/file ownership to the corresponding UID/GID when uploading objects.

Under the [standalone IAM service](./Standalone-IAM) there is no per-user POSIX identity to map: every account, root included, gets the process-wide `--iam-standalone-default-uid`/`-gid`/`-project-id` (all default `0`), so per-user file ownership is unavailable and those ids must be ones the gateway can actually chown to, or writes fail with `operation not permitted`. The gateway warns at startup when `--chuid`/`--chgid` are set and its euid is not `0`. See [Setup & Gateway Integration](./Standalone-IAM-Setup).

These options affect only paths created by the gateway; they do not recursively
change existing buckets or objects. The process normally needs root or
`CAP_CHOWN` to assign an account UID or GID that differs from its own. The two
flags are independent: when only one is enabled, the other ID remains the
gateway process's effective UID or GID on a newly chowned path.

### Bucket symlinks

***
```
   --bucketlinks       allow symlinked directories at bucket level to be treated as buckets (default: false) [$VGW_BUCKET_LINKS]
```
Use `--bucketlinks` to include top-level symlinks to directories in
`ListBuckets`. Object paths below such a bucket follow the symlink target, so
this option can intentionally expose a directory outside the gateway root.
The option controls discovery, not access control: disabling it does not make
an existing top-level symlink safe from a direct request that names it. Only
create links to trusted targets and use filesystem permissions to protect the
target.

Within a bucket, the gateway rejects object paths through absolute symlinks,
symlinks that climb outside the bucket, and symlink loops with `AccessDenied`.
Object and version listings omit those paths. For a symlinked bucket, the
boundary is its target directory. A direct GET can follow a relative link
that stays inside the bucket; DELETE of the link removes the link itself.

`--allow-outside-symlinks` (`VGW_ALLOW_OUTSIDE_SYMLINKS`) restores the old
behavior. Only enable it if everyone who can create links in a bucket is
trusted to access any file the gateway process can reach. The default
check is performed before the filesystem operation; it does not protect
against concurrent replacement of a checked path.

### Default POSIX ACL inheritance

`--inherit-default-acl` (`VGW_INHERIT_DEFAULT_ACL`) makes newly published
objects inherit the destination directory's default ACL. If the directory
does not exist when the upload starts, the closest existing parent supplies
the ACL. The owner permissions come from `--file-perms`; that mode also
caps the inherited group and other permissions. Overwriting an object
does not preserve ACLs set on the old file itself.

This requires Linux and `O_TMPFILE`; it does not apply to named temporary
files, multipart part files, or archived versions. On delete, the gateway
preserves an empty parent directory with a default ACL distinct from its
parent's. The preserved directory can still appear as a common prefix and
prevents uploading a file at the same path.

### Write durability

`--fsync` (`VGW_FSYNC`) flushes newly published object data, metadata and
the enclosing directory entries through the bucket before acknowledging
the write. Enable it when acknowledged objects must survive power loss
on storage that honors `fsync`. It adds I/O latency and is off by default.

### Excluded directory names

Use `--exclude-dirs` (`VGW_EXCLUDE_DIRS`) to reserve directory names at any
depth, for example `.zfs` on ZFS. Pass single names, not paths; repeat the
flag or separate names with commas in `VGW_EXCLUDE_DIRS`. Matching is
case-insensitive. Object and version listings skip excluded directories and
their contents, but still list regular files with the same name. Requests for
keys under an excluded directory fail with `ReservedObjectKey`. Excluded
names are also rejected as bucket names and omitted from bucket listings.
The gateway always excludes its own `.sgwtmp` directory at the bucket root.

### Versioning storage

***
```
   --versioning-dir value     the directory path to enable bucket versioning [$VGW_VERSIONING_DIR]
```
Versioning support is currently experimental. To enable it, supply an
existing directory that is outside the gateway root. The backend rejects a
missing path, a non-directory, or a directory contained by the gateway root.
The directory becomes a shadow namespace for non-current versions; current
versions remain in the normal object namespace.

This option enables versioning capability globally, but each bucket must
still be switched to `Enabled` or `Suspended` through the S3 versioning API.
Use storage with capacity and durability equivalent to the primary object
namespace. See [Versioning](./POSIX-versioning) for details.

### Creation permissions

***
```
   --dir-perms value       default directory permissions for new directories (default: 0755) [$VGW_DIR_PERMS]
```
The default requested mode for new directories is `0755`. This applies to
buckets, object parent directories, multipart temporary directories,
versioning directories, `.sgwtmp`, and `.vgwlocks` paths created by the
backend. Directory creation uses normal POSIX semantics, so the process umask
can remove permission bits. Existing directories are not changed.
***
```
   --file-perms value      default file permissions for new objects (default: 0644) [$VGW_FILE_PERMS]
```
`--file-perms` sets the mode of newly created object and multipart-part files.
The value must be between `0000` and `0777`; the default is `0644`. The
gateway applies this mode explicitly after creating the temporary file, so
the process umask does not reduce it. This option does not chmod existing
objects and does not change directory modes; use `--dir-perms` for
directories.

Specify both permission values in octal form, such as `0750` and `0640`.
`--file-perms` accepts only `0000` through `0777`; startup rejects larger
values. Extremely restrictive modes can prevent the gateway itself from
completing later operations after it creates a path.

### Filesystem concurrency

***
```
   --concurrency value     maximum concurrent actions allowed (default: 5000) [$VGW_POSIX_CONCURRENCY]
```
The `--concurrency` option limits the maximum number of concurrently running
POSIX backend actions. It must be positive. The limiter provides backpressure
for filesystem-heavy syscalls such as `stat`, directory reads, xattr access,
and data operations. Once all slots are occupied, later requests wait for a
slot; sustained queueing increases latency and can cause client or proxy
timeouts.

The default of 5000 is intended for highly concurrent deployments. Lower it
for filesystems with limited parallelism or strict resource limits. Raise it
only after measuring filesystem latency, process thread growth, file
descriptors, and memory.

### Buffered I/O size

***
```
   --io-buffer-size value  buffer size in bytes used by POSIX put/get/part read and write paths (default: 1048576) [$VGW_POSIX_IO_BUFFER_SIZE]
```
`--io-buffer-size` controls buffers used by buffered copy and range-read
paths. The default is 1 MiB (`1048576` bytes); a value less than or equal to
zero also selects that default. Larger buffers can reduce copy overhead for
large sequential transfers, but increase memory held by concurrently active
I/O paths. Buffers are pooled for reuse, so retained memory can approach the
buffer size multiplied by the number of concurrently active buffered
operations. Benchmark against the target filesystem rather than assuming a
larger value is faster.

### Metadata storage

***
```
   --sidecar value         use provided sidecar directory to store metadata [$VGW_META_SIDECAR]
   --nometa                disable metadata storage (default: false) [$VGW_META_NONE]
```
By default for the POSIX backend, metadata is stored using extended attributes
(xattrs). On filesystems that do not support xattrs, use `--sidecar` to store
metadata in a separate directory or `--nometa` to disable metadata storage.
`--sidecar` and `--nometa` are mutually exclusive.

The sidecar path must already exist, must be a directory, and cannot be
inside the gateway root. Keep it on durable storage and back it up with the
object namespace; out-of-band object changes do not update or remove sidecar
records.

`--nometa` silently discards metadata writes and returns no stored metadata
on reads. ETags, checksums, ACLs, policies, tags, ownership controls, CORS,
website configuration, version IDs, retention, and legal holds therefore
cannot be relied on across requests. It is intended primarily for exposing a
pre-existing read-only dataset, usually together with global `--readonly`.
See [Metadata](./POSIX-metadata) for the storage layouts and limitations.

### Temporary-file strategy

***
```
   --disableotmp           disable O_TMPFILE support for new objects (default: false) [$VGW_DISABLE_OTMP]
```
The `--disableotmp` option disables use of the Linux `O_TMPFILE` flag when creating temporary files for in-progress uploads. By default, the gateway uses `O_TMPFILE` when the underlying filesystem supports it for safer atomic object writes (see [Atomic actions](#atomic-actions) below). Use this option if you encounter compatibility issues with your filesystem or kernel version that does not properly support `O_TMPFILE`. When disabled, the gateway falls back to creating named temporary files in the `.sgwtmp` directory.

`O_TMPFILE` is attempted independently for each target filesystem. A normal
unsupported-filesystem error automatically falls back to named temporary
files; use `--disableotmp` when the filesystem or kernel advertises support
but behaves incorrectly.

### Multipart assembly copies

***
```
   --disable-copy-file-range   explicitly copy multipart upload parts instead of using copy_file_range (default: false) [$VGW_DISABLE_COPY_FILE_RANGE]
```
The `--disable-copy-file-range` option disables use of the `copy_file_range` system call when assembling multipart uploads. By default, the gateway uses `copy_file_range` to efficiently copy part data into the final object, which can leverage filesystem-level copy-on-write optimizations. However, some NFS servers may hang when `copy_file_range` is used. Use this option if you experience hangs or errors during multipart upload completion on NFS or other network filesystems. When disabled, the gateway falls back to a standard userspace data copy. See [MultiPart Optimizations](./MultiPart-Optimizations) for details.

### Conditional-publish locking

***
```
   --object-lock-mode value        lock mode for conditional object publishes: flock, fcntl, local, or none (default: flock) [$VGW_OBJECT_LOCK_MODE]
   --disable-object-lock-file      deprecated alias for --object-lock-mode=local [$VGW_DISABLE_OBJECT_LOCK_FILE]
```

This is **publish locking for conditional writes**, not S3 Object Lock
retention or legal hold. For `PutObject` and `CompleteMultipartUpload` requests
carrying `If-Match` or `If-None-Match`, the backend must serialize the final
condition check and publication for each key:

| Mode | Scope and behavior |
|---|---|
| `flock` | Default. Uses an advisory `flock` lock on Unix and `LockFileEx` on Windows. Can coordinate gateway processes only when the shared filesystem implements coherent locks across every client. |
| `fcntl` | Uses POSIX record locking. Not supported on Windows. Can coordinate processes only when the filesystem and mount options provide coherent cross-node `fcntl` locks. |
| `local` | Uses only an in-process striped lock. Safe for one gateway process, but cannot make conditional writes atomic across multiple gateway processes sharing the root. |
| `none` | Rejects conditional object writes as `NotImplemented`; unconditional writes continue to work. |

Shared modes create persistent, empty lock files below
`<gateway-root>/.vgwlocks/`, sharded by bucket and object key. Startup verifies
that the selected primitive can acquire a lock locally, but cannot prove that
a network filesystem coordinates it correctly across nodes. Verify the
filesystem's locking guarantees before running multiple gateways.

`--disable-object-lock-file` is retained for compatibility and selects
`local`. Do not use it in new configurations. Combining it with an explicit
mode other than `local` is a startup error.

### Direct I/O

***
```
   --enable-odirect        enable best-effort O_DIRECT for object data reads/writes (default: false) [$VGW_ENABLE_O_DIRECT]
```

On Linux, `--enable-odirect` asks the POSIX backend to bypass the page cache
for `PutObject`, `UploadPart`, `GetObject`, and `GetPart` on in-progress
uploads. `GetPart` reads from completed objects remain buffered. Direct I/O
is best-effort: if the filesystem rejects `O_DIRECT`, or a runtime read/write
does not meet the filesystem's alignment requirements, the operation reopens
the file for buffered I/O and continues. A warning is logged once per
affected operation type.

Internal file-to-file work such as multipart assembly, copy, restore, and
version snapshots remains buffered. Non-Linux builds do not perform direct
I/O. Direct I/O can reduce page-cache pollution for large streaming
workloads, but can also reduce performance; test it with the actual kernel,
filesystem, mount options, and transfer sizes.

### Default ETag

***
```
   --default-etag value    default ETag for objects without stored ETag metadata [$VGW_DEFAULT_ETAG]
```

Files placed directly in the transparent filesystem namespace do not have the
ETag metadata that versitygw stores during an upload. `--default-etag`
supplies a constant fallback for those files in GET, HEAD, listing, copy, and
precondition processing. When unset, their ETag is empty.

The gateway does not calculate or persist this value from file contents, and
the same configured value is returned for every metadata-less file. It can
therefore make cache validation and ETag preconditions less precise. Use it
only when clients require a non-empty ETag for files created outside the
gateway, and configure the same value on every gateway serving the root.

The configured string is used verbatim; include any quotation marks required
by your clients. For example, a shell argument for the HTTP value
`"external"` can be written as `--default-etag '"external"'`.

### Checksum-derived ETags

***
```
   --data-integrity-etag   use data-integrity checksum-derived ETags instead of MD5-based ETags (default: false) [$VGW_DATA_INTEGRITY_ETAG]
```

By default, regular uploads use an MD5 ETag and completed multipart uploads
use the conventional MD5-of-part-ETags form. With `--data-integrity-etag`,
new writes use quoted, algorithm-qualified checksum ETags:

| Write | ETag form |
|---|---|
| Single PUT | `"ALGORITHM-<base64-checksum>"` |
| Multipart part | `"CRC64NVME-<base64-part-checksum>"` |
| Completed multipart, full-object checksum | `"ALGORITHM-<base64-whole-object-checksum>"` |
| Completed multipart, composite checksum | `"ALGORITHM-<base64-composite-checksum>-<part-count>"` |

The client-selected checksum algorithm is used when available; otherwise the
gateway computes CRC64NVME. This changes ETag identity, not the object's data
or checksum response fields. Existing objects keep their stored ETags, so
enabling or disabling the option does not rewrite them.

This option may improve write performance by removing the separate MD5
calculation and its per-byte hashing overhead. The benefit depends on the
workload and checksum path, so benchmark it with representative transfers.
Enable it only when clients do not require MD5-compatible ETags.

These ETags are deliberately not MD5 digests. Clients that parse ETags as
hexadecimal MD5 values, deduplicate by MD5, or construct multipart ETags
themselves may be incompatible. Configure the option consistently across all
gateway instances sharing a backend.
***

## Related global options

Several global options materially change POSIX behavior:

| Global option | POSIX effect |
|---|---|
| `--copy-object-threshold` | Limits the source object size for `CopyObject` and the copied byte count for `UploadPartCopy`; defaults to 5 GiB |
| `--mp-max-parts` | Limits the number of parts accepted by multipart completion; defaults to 10,000 |
| `--disable-strict-bucket-names` | Relaxes frontend bucket checks while the backend still rejects empty, reserved, absolute, or separator-containing names; nonstandard names can remain absent from listings |
| `--readonly` | Rejects all mutating S3 operations; useful when exposing an existing filesystem |
| `--disable-acl` | Disables gateway ACL enforcement and ignores ACL request headers |

Global options must appear before `posix`; backend options must appear after
it. See [Global Options](./Global-Options).

## Object name mapping

Buckets map to top-level directories below the gateway root. They do not have
to be created through VersityGW: existing directories that pass bucket-name
validation appear in `ListBuckets`. Top-level regular files and internal
directories with invalid bucket names are ignored. Top-level directory
symlink discovery is controlled by `--bucketlinks`.

Object keys map to directories and files by splitting the key on `/`. For
example:
```
gateway root: /mnt/fs/gateway
bucket: mybucket
object: 2023/Jan/myobject
```
maps to:
```
/mnt/fs/gateway/mybucket/2023/Jan/myobject
```

An object key ending in `/` maps to a directory rather than a regular file.

## Limitations

- In the default metadata mode, startup tests xattr support on the gateway
  root and fails if the test cannot store metadata. Sidecar and no-metadata
  modes have different limitations described above.
- All filesystem operations run as the gateway process identity. VersityGW
  does not switch its effective UID/GID for each IAM request.
  `--chuid`/`--chgid` change ownership of new paths but do not change this
  access model. A root process can bypass most Unix permission checks; an
  unprivileged process is limited by its own permissions.
- Object listings do not traverse symlinks. A direct GET follows an object
  symlink, while DELETE removes the symlink rather than its target.
- Out-of-band changes to data files do not update stored ETags, checksums,
  tags, policies, or other gateway metadata. Coordinate transparent-namespace
  writers or accept that metadata can become stale.
- Filesystem `ENOSPC` failures are returned as HTTP 507
  `InsufficientStorage`; quota exhaustion is returned as `QuotaExceeded`.
- A PUT can replace a regular file but not a directory at the same key; that
  conflict returns `ExistingObjectIsDirectory`. A regular file used where a
  parent directory is needed returns `ObjectParentIsFile`.
- A trailing-slash key represents a directory object and must have zero
  content length. Multipart creation for such a key, or a non-empty PUT,
  returns `DirectoryObjectContainsData`.
- Multipart completion copies part data into the final object. The backend
  uses `copy_file_range` where possible and otherwise performs userspace
  copies, which can temporarily require additional I/O and storage bandwidth.
  See [Multipart Optimizations](./MultiPart-Optimizations).

## Advanced details

### Temporary files
The gateway needs temporary storage for in-flight object uploads and
multipart uploads.

While PUT and UploadPart operations are in progress, the gateway uses
temporary files. When supported, `O_TMPFILE` creates unnamed files that the
filesystem automatically reclaims if the upload does not publish them.
Otherwise the gateway creates a unique name below the bucket's `.sgwtmp`
directory and performs best-effort cleanup after failures.

The create multipart upload API will create the following directory:
```
<bucket>/.sgwtmp/multipart/<obj-hash>/<uploadid>
```
`<obj-hash>` is the SHA-256 hash of the object key and `<uploadid>` is the
UUID returned by CreateMultipartUpload. Each part is stored by part number.

This allows multiple uploads in progress for the same object name (as supported by AWS S3), listing of all in progress multipart uploads, and listing of multipart upload parts.

Clients remove an incomplete multipart upload with AbortMultipartUpload.

### Atomic actions
Because writing a file in place is not atomic, the backend writes to a
temporary file and publishes the completed file into the object namespace.
Concurrent unconditional writes to the same key therefore produce one
complete uploaded value, not mixed bytes from multiple requests. The last
successful publication wins. Multipart parts use the same strategy and can
be overwritten.

With `O_TMPFILE`, the object or part is written to an unnamed open file. Once
the request has completed successfully, that file is linked into the
namespace at the destination. Closing an unpublished file automatically
reclaims it after a request failure or process exit.

If O_TMPFILE is not available within the filesystem, then the gateway will create a temporary unique filename within the temp directory.  For example with object PUT:
```
<bucket>/.sgwtmp/<obj-hash>.<random>
```
`<obj-hash>` is the SHA-256 hash of the object key and `<random>` is a random
string. An UploadPart temporary name has this form:
```
<bucket>/.sgwtmp/multipart/<obj-hash>/<uploadid>/<part>.<random>
```
The `<obj-hash>` is a sha256 hash of the object name, the `<uploadid>` is a uuid returned from the create multipart request, the `<part>` is the integer part number, and `<random>` is a random string.

The gateway attempts to clean up named temporary files after failed requests,
but a crash can leave them behind.