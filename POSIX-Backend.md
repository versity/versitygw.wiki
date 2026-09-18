The POSIX backend stores S3 objects within a filesystem.

# Functional Operations
✅ - working<br>
❌ - not supported<br>
🧪 - experimental
<table>
<tr>
<td> Bucket </td> <td> Object </td> <td> Multipart Uploads </td>
</tr>
<tr>
<td valign="top">

✅ Create Bucket<br>
✅ Delete Bucket<br>
✅ Get Bucket Headers<br>
✅ List Buckets<br>
✅ Set Bucket ACL<br>
✅ Get Bucket ACL<br>
✅ Set Bucket Tags<br>
✅ Get Bucket Tags<br>
✅ Delete Bucket Tags<br>
✅ Get Bucket Policy<br>
✅ Put Bucket Policy<br>
✅ Delete Bucket Policy<br>
✅ Put Object Lock Configuration<br>
✅ Get Object Lock Configuration<br>
✅ Put Bucket Ownership Controls<br>
✅ Get Bucket Ownership Controls<br>
✅ Delete Bucket Ownership Controls<br>
✅ Put Bucket Cors<br>
✅ Get Bucket Cors<br>
✅ Delete Bucket Cors<br>
✅ Change Bucket Owner<br>
✅ List Buckets And Owners<br>
✅ Put Bucket Versioning<br>
✅ Get Bucket Versioning

</td>
<td valign="top">

✅ Put Object<br>
✅ Delete Object<br>
✅ Delete Objects<br>
✅ Get Object<br>
✅ Get Object Headers<br>
✅ Get Object Attributes<br>
✅ List Objects<br>
✅ List Objects (v2)<br>
✅ Set Object Tags<br>
✅ Get Object Tags<br>
✅ Delete Object Tags<br>
✅ Copy Object<br>
✅ Put Object Legal Hold<br>
✅ Get Object Legal Hold<br>
✅ Put Object Retention<br>
✅ Get Object Retention<br>
✅ List Object Versions<br>
❌ Restore Object<br>
❌ Set Object ACL<br>
❌ Get Object ACL<br>
❌ Select Object Content

</td>
<td valign="top">

✅ Create Multipart Upload<br>
✅ Complete Multipart Upload<br>
✅ Abort Multipart Upload<br>
✅ List Multipart Uploads<br>
✅ List Multipart Upload Parts<br>
✅ Put Object Part<br>
✅ Upload Part Copy

</td>
</tr>
</table>

# Filesystem compatibility
The filesystem must have the ability to store extended attributes.

# Command
```
versitygw [global options] posix [command options]
```

# Args
The gateway root directory must be specified with the posix subcommand. The gateway root tells the gateway what directory to host as the S3 service.  This can be a filesystem mount point directory, but more commonly would be a sub-directory within the filesystem to store data associated with the S3 service.  For example, if there is an xfs filesystem mounted at `/mnt/datastore`, the gateway could host the entire filesystem by specifying `/mnt/datastore` or a subdirectory such as `/mnt/datastore/gateway1`. Note that the directory must exist before starting the gateway. The specified directory arg is now considered the "gateway root".

***
```
   --chuid     chown newly created files and directories to client account UID (default: false) [$VGW_CHOWN_UID]
   --chgid     chgrp newly created files and directories to client account GID (default: false) [$VGW_CHOWN_GID]
```
When multi-tenant accounts include UID and GID, these settings will enable setting the directory/file ownership to the corresponding UID/GID when uploading objects.

Under the [standalone IAM service](./Standalone-IAM) there is no per-user POSIX identity to map: every account, root included, gets the process-wide `--iam-standalone-default-uid`/`-gid`/`-project-id` (all default `0`), so per-user file ownership is unavailable and those ids must be ones the gateway can actually chown to, or writes fail with `operation not permitted`. The gateway warns at startup when `--chuid`/`--chgid` are set and its euid is not `0`. See [Setup & Gateway Integration](./Standalone-IAM-Setup).
***
```
   --bucketlinks       allow symlinked directories at bucket level to be treated as buckets (default: false) [$VGW_BUCKET_LINKS]
```
Use `--bucketlinks` option to enable symlinks to directories at the top level bucket directory level.
***
```
   --versioning-dir value     the directory path to enable bucket versioning [$VGW_VERSIONING_DIR]
```
Versioning support is currently experimental. To enable versioning, supply a top level directory separate from the posix gateway root directory with the `--versioning-dir` option. This will enable a shadow namespace to store non-current versions of objects. See [Versioning](./POSIX-versioning) for more details.
***
```
   --dir-perms value       default directory permissions for new directories (default: 0755) [$VGW_DIR_PERMS]
```
The default permissions mode when creating new directories is 0755. Use `--dir-perms` option to set a different mode for any new directory that the gateway creates. This applies to buckets created through the gateway as well as any parent directories automatically created with object uploads.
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
***
```
   --concurrency value     maximum concurrent actions allowed (default: 5000) [$VGW_POSIX_CONCURRENCY]
```
The `--concurrency` option limits the maximum number of concurrent filesystem operations the POSIX backend will perform simultaneously. The default of 5000 is suitable for most deployments. Lowering this value can reduce contention on heavily loaded systems or filesystems with limited parallelism. Raising it may improve throughput on high-core-count systems with fast storage.
***
```
   --io-buffer-size value  buffer size in bytes used by POSIX put/get/part read and write paths (default: 1048576) [$VGW_POSIX_IO_BUFFER_SIZE]
```
`--io-buffer-size` controls buffers used by buffered copy and range-read
paths. The default is 1 MiB (`1048576` bytes); a value less than or equal to
zero also selects that default. Larger buffers can reduce copy overhead for
large sequential transfers, but increase memory held by concurrently active
I/O paths. Benchmark against the target filesystem rather than assuming a
larger value is faster.
***
```
   --sidecar value         use provided sidecar directory to store metadata [$VGW_META_SIDECAR]
   --nometa                disable metadata storage (default: false) [$VGW_META_NONE]
```
By default for POSIX backend, metadata is stored using extended attributes (xattrs). However, on filesystems that do not support xattrs, these are alternative options. See [Metadata](./POSIX-metadata) for more details.
***
```
   --disableotmp           disable O_TMPFILE support for new objects (default: false) [$VGW_DISABLE_OTMP]
```
The `--disableotmp` option disables use of the Linux `O_TMPFILE` flag when creating temporary files for in-progress uploads. By default, the gateway uses `O_TMPFILE` when the underlying filesystem supports it for safer atomic object writes (see [Atomic actions](#atomic-actions) below). Use this option if you encounter compatibility issues with your filesystem or kernel version that does not properly support `O_TMPFILE`. When disabled, the gateway falls back to creating named temporary files in the `.sgwtmp` directory.
***
```
   --disable-copy-file-range   explicitly copy multipart upload parts instead of using copy_file_range (default: false) [$VGW_DISABLE_COPY_FILE_RANGE]
```
The `--disable-copy-file-range` option disables use of the `copy_file_range` system call when assembling multipart uploads. By default, the gateway uses `copy_file_range` to efficiently copy part data into the final object, which can leverage filesystem-level copy-on-write optimizations. However, some NFS servers may hang when `copy_file_range` is used. Use this option if you experience hangs or errors during multipart upload completion on NFS or other network filesystems. When disabled, the gateway falls back to a standard userspace data copy. See [MultiPart Optimizations](./MultiPart-Optimizations) for details.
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
***
```
   --enable-odirect        enable best-effort O_DIRECT for object data reads/writes (default: false) [$VGW_ENABLE_O_DIRECT]
```

On Linux, `--enable-odirect` asks the POSIX backend to bypass the page cache
for `PutObject`, `UploadPart`, and `GetObject` data files. It is best-effort:
if the filesystem rejects `O_DIRECT`, or a runtime read/write does not meet
the filesystem's alignment requirements, the operation reopens the file for
buffered I/O and continues. A warning is logged once per affected operation
type.

Internal file-to-file work such as multipart assembly, copy, restore, and
version snapshots remains buffered. Non-Linux builds do not perform direct
I/O. Direct I/O can reduce page-cache pollution for large streaming
workloads, but can also reduce performance; test it with the actual kernel,
filesystem, mount options, and transfer sizes.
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

# Object name mapping
The buckets are mapped to top level directories under the gateway root directory. These directories do not have to be created by the gateway. Existing directories within the gateway root will be seen as buckets in the list-buckets API. Any files in the gateway root are ignored, since all objects must be within a bucket in S3.

The object names are mapped to directories/files within the filesystem by splitting the object names on the `/` separator. For example, the following object:
```
gateway root: /mnt/fs/gateway
bucket: mybucket
object: 2023/Jan/myobject
```
Would translate to the following file within the filesystem:
```
/mnt/fs/gateway/mybucket/2023/Jan/myobject
```

Object names ending in `/` will create a directory within the filesystem instead of a file.

# Limitations
FS extended attribute support: The gateway uses file/directory xattrs to store metadata. The gateway will attempt to run a validation check on startup for xattr support.

The object listings will not traverse symlinks. An object GET on a symlink will get the file the symlink references, and an object DELETE will delete the symlink.

If the gateway is run as root, the only access permissions enforced are from the bucket and object ACLs.  The gateway user accounts are **not** mapped to local unix accounts.

If the gateway is run as a user, then the gateway will only be able to access/write files based on that user's permissions.

When the underlying filesystem has no space remaining, write operations (PutObject, UploadPart, CreateMultipartUpload, etc.) will fail with HTTP `507 Insufficient Storage` and the error code `NoSpaceLeftOnDevice`.

FS/Kernel copy_file_range() support: Multi-part upload parts are written as individual files within the filesystem temporary directory  for upload-part API (see advanced topic), and then copied to the final object file for the complete-multipart-upload API. The copy will try to use the optimized filesystem copy_file_range() calls when possible, but will fallback to standard data copy when not available. The optimizations are filesystem dependent, and ideally would just be a metadata update utilizing internal copy on write behavior. Some filesystems may optimize this with still copying the data, but with a single system call. The fallback behavior is just a standard userspace data copy, meaning that multipart uploads will effectively be written twice to storage. Once with the original put part, and a second time with the complete upload copy into place. Choosing an optimized filesystem filesystem can possibly double performance for these cases. See [MultiPart Optimizations](./MultiPart-Optimizations) for details.

Object PUTs will overwrite files but not directories. If a directory already exists with the same name as the object, the PUT will fail with ExistingObjectIsDirectory.

Object names are translated into directory components by splitting on "/" separator. If a directory within the object name already exists as a file instead of a directory, then the PUT will fail with ObjectParentIsFile.

An object with a trailing "/" is interpreted as a directory.  So put-object with trailing "/" will create a directory in the filesystem.  This means that the content length must be 0 for all directory type objects since there is no data payload for directories in the filesystem. It is also an error to create a multipart upload with a trailing "/" in the key. The create multipart upload with trailing "/" or put-object with a trailing "/" and non-0 content length will have the error DirectoryObjectContainsData returned.

# Advanced details
## Temporary files
There are two cases where the gateway needs temporary storage. The first is for inflight object uploads (see Atomic actions below), and the second is for in progress multipart uploads.

While PUT and PUT part operation are in progress, the gateway will make use of temporary files. If the filesystem supports O_TMPFILE, this is used when possible to create temporary files that are inflight. The advantage of O_TMPFILE is that these are automatically removed by the filesystem when the file handle is closed if the gateway does not complete the upload. When not available the system will create a unique temp file name within the .sgwtmp directory under the bucket directory, and do a best effort cleanup on failures.

The create multipart upload API will create the following directory:
```
<bucket>/.sgwtmp/multipart/<obj-hash>/<uploadid>
```
The `<obj-hash>` is a sha256 hash of the object name, and the `<uploadid>` is a uuid returned from the create multipart request. The parts are uploaded as files within this directory named by part id.

This allows multiple uploads in progress for the same object name (as supported by AWS S3), listing of all in progress multipart uploads, and listing of multipart upload parts.

The multipart uploads can be removed by the s3 client with the abort-multipart-upload API.

## Atomic actions
Since creating and writing to a file is not atomic, the posix backend uses temporary files to uphold the atomic semantics of an object PUT. The expected behavior of a client uploading two objects with the same name simultaneously is that the last object to complete uploading will be the resulting object in entirety.  Meaning that the object will not be some combination of writes from one and the other with the file. The file will be only the complete object uploaded by one of these sessions, whichever happened to be the last one to complete uploading. This is true for both object PUTs and multipart part PUTs. Since parts can be overwritten in the same way that objects can.

This is achieved in one of two ways. If the filesystem supports O_TMPFILE, then the object or part is written to the open file handle while the upload is in progress.  This allows simultaneous uploads of the same files because the gateway is writing to different file handles. Once the request is completely uploaded and successful so far, the open file handle is linked into the filesystem namespace as the appropriate name.  This linking is atomic and upholds the atomic upload semantics. If the request is not successful or if the gateway crashes, the filesystem automatically reclaims the storage space when the file handle is closed.

If O_TMPFILE is not available within the filesystem, then the gateway will create a temporary unique filename within the temp directory.  For example with object PUT:
```
<bucket>/.sgwtmp/<obj-hash>.<random>
```
The `<obj-hash>` is a sha256 hash of the object name, and `<random>` is a random string. For example mutlipart part PUT:
```
<bucket>/.sgwtmp/multipart/<obj-hash>/<uploadid>/<part>.<random>
```
The `<obj-hash>` is a sha256 hash of the object name, the `<uploadid>` is a uuid returned from the create multipart request, the `<part>` is the integer part number, and `<random>` is a random string.

The gateway will attempt to cleanup these files for unsuccessful upload, but may leave files behind if it crashes.