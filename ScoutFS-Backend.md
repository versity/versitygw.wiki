The ScoutFS backend stores S3 objects within a scoutfs filesystem. The primary difference between this and the `posix` backend is:
* enables complete-multipart-upload optimizations on ScoutFS filesystem
* optional glacier mode when used with archiving ScoutFS filesystem (ScoutAM)

Because of the complete-multipart-upload optimizations, it is recommended to always use `scoutfs` backend when configuring for ScoutFS filesystem even when ScoutAM is not in use.

# Functional Operations
✅ - working<br>
❌ - not supported

<table>
<tr>
<td> Bucket </td> <td> Object </td> <td> Multipart Uploads </td>
</tr>
<tr>
<td valign="top">

✅ Create Bucket<br>
✅ Delete Bucket<br>
✅ Get Bucket Headers<br>
✅ Get Object Attributes<br>
✅ List Buckets<br>
✅ Set Bucket ACL<br>
✅ Get Bucket ACL<br>
✅ Set Bucket Tags<br>
✅ Get Bucket Tags<br>
✅ Delete Bucket Tags<br>
✅ Get Bucket Policy<br>
✅ Put Bucket Policy<br>
✅ Put Bucket Versioning<br>
✅ Get Bucket Versioning

</td>
<td valign="top">

✅ Put Object<br>
✅ Delete Object<br>
✅ Delete Objects<br>
✅ Get Object<br>
✅ Get Object Headers<br>
✅ List Object Versions<br>
✅ List Objects<br>
✅ List Objects (v2)<br>
✅ Set Object Tags<br>
✅ Get Object Tags<br>
✅ Delete Object Tags<br>
✅ Copy Object<br>
✅ Put Object Lock Configuration<br>
✅ Get Object Lock Configuration<br>
✅ Put Object Legal Hold<br>
✅ Get Object Legal Hold<br>
✅ Put Object Retention<br>
✅ Get Object Retention<br>
✅ Restore Object<br>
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

# Command
```
versitygw [global options] scoutfs [command options]
```

# Args
The gateway root directory must be specified with the scoutfs subcommand. The gateway root tells the gateway what directory to host as the S3 service.  This can be a filesystem mount point directory, but more commonly would be a sub-directory within the filesystem to store data associated with the S3 service.  For example, if there is a filesystem mounted at `/mnt/datastore`, the gateway could host the entire filesystem by specifying `/mnt/datastore` or a subdirectory such as `/mnt/datastore/gateway1`. Note that the directory must exist before starting the gateway. The specified directory arg is now considered the "gateway root".

***
```
   --glacier, -g  enable glacier emulation mode (default: false) [$VGW_SCOUTFS_GLACIER]
```
Enabling `glacier` option will enable the Glacier compatibility APIs when ScoutFS archiving enabled using ScoutAM. See [Glacier Mode](./ScoutFS-Backend#glacier-mode) below.
***
```
   --chuid     chown newly created files and directories to client account UID (default: false) [$VGW_CHOWN_UID]
   --chgid     chown newly created files and directories to client account GID (default: false) [$VGW_CHOWN_GID]
```
When multi-tenant accounts include UID and GID, these settings will enable setting the directory/file ownership to the corresponding UID/GID when uploading objects.
***
```
   --bucketlinks       allow symlinked directories at bucket level to be treated as buckets (default: false) [$VGW_BUCKET_LINKS]
```
Use `--bucketlinks` option to enable symlinks to directories at the top level bucket directory level.
***
```
   --projectid         set project id on newly created buckets, files, and directories to client account ProjectID (default: false) [$VGW_SET_PROJECT_ID]
```
When multi-tenant accounts include a ProjectID, enabling `--projectid` will set the ScoutFS project ID on newly created buckets, files, and directories to the corresponding project ID from the client account. This is used for project-level quota and reporting in ScoutFS.
***
```
   --versioning-dir value  the directory path to enable bucket versioning [$VGW_VERSIONING_DIR]
```
Versioning support requires supplying a top level directory separate from the scoutfs gateway root directory with the `--versioning-dir` option. This will enable a shadow namespace to store non-current versions of objects. See [Versioning](./POSIX-versioning) for more details.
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
The value must be between `0000` and `0777`; the default is `0644`. The mode
is applied explicitly rather than reduced by the process umask. Existing
files are unchanged, and `--dir-perms` separately controls new directories.
***
```
   --disable-noarchive  disable setting noarchive for multipart part uploads (default: false) [$VGW_DISABLE_NOARCHIVE]
```
The default behavior of the gateway is to automatically set the noarchive flag on the multipart upload parts while the multipart upload is in progress. This is to prevent the parts from being archived since they are temporary and will be deleted after the multipart upload is completed or aborted. The `--disable-noarchive` option can be set to true to disable this behavior.
***
```
   --object-lock-mode value  lock mode for conditional object publishes: local or none (default: none) [$VGW_OBJECT_LOCK_MODE]
```

This option controls publish serialization for `PutObject` and
`CompleteMultipartUpload` requests carrying `If-Match` or `If-None-Match`; it
is unrelated to S3 Object Lock retention and legal hold.

| Mode | Scope and behavior |
|---|---|
| `none` | Default. Conditional object writes are rejected as `NotImplemented`; unconditional writes continue to work. |
| `local` | Serializes the final condition check and publication within one gateway process. It is not safe for conditional writes across multiple gateway processes sharing the ScoutFS root. |

The ScoutFS backend does not offer the POSIX backend's `flock` or `fcntl`
shared-lock modes. A deployment with multiple gateway processes therefore
cannot currently provide atomic conditional writes through this backend.
***
```
   --concurrency value     maximum concurrent actions allowed (default: 5000) [$VGW_POSIX_CONCURRENCY]
```
The `--concurrency` option limits the maximum number of concurrent filesystem operations the ScoutFS backend will perform simultaneously. The default of 5000 is suitable for most deployments. Lowering this value can reduce contention on heavily loaded systems, while raising it may improve throughput on high-core-count systems with fast storage.

***
```
   --default-etag value    default ETag for objects without stored ETag metadata [$VGW_DEFAULT_ETAG]
```

Files created directly in ScoutFS do not have versitygw's stored ETag
attribute. `--default-etag` supplies a constant fallback for those files in
GET, HEAD, listing, copy, and precondition processing. When unset, their ETag
is empty.

The value is not calculated from file contents and is identical for every
metadata-less file, so it can make cache validation and ETag preconditions
less precise. Configure the same fallback on every gateway sharing the
filesystem.
***
```
   --data-integrity-etag   use data-integrity checksum-derived ETags instead of MD5-based ETags (default: false) [$VGW_DATA_INTEGRITY_ETAG]
```

When enabled, new regular and multipart uploads use quoted,
algorithm-qualified checksum ETags instead of MD5-based ETags:

| Write | ETag form |
|---|---|
| Single PUT | `"ALGORITHM-<base64-checksum>"` |
| Multipart part | `"CRC64NVME-<base64-part-checksum>"` |
| Completed multipart, full-object checksum | `"ALGORITHM-<base64-whole-object-checksum>"` |
| Completed multipart, composite checksum | `"ALGORITHM-<base64-composite-checksum>-<part-count>"` |

The client-selected checksum algorithm is used when available; CRC64NVME is
computed when needed. Existing objects retain their stored ETags.

This option may improve write performance by removing the separate MD5
calculation and its per-byte hashing overhead. The benefit depends on the
workload and checksum path, so benchmark it with representative transfers.
Enable it only when clients do not require MD5-compatible ETags. Clients that
assume every ETag is a hexadecimal MD5 digest may be incompatible, and all
gateway instances sharing the filesystem should use the same setting.
***

The POSIX-only `--io-buffer-size` and `--enable-odirect` options are not
available on the ScoutFS subcommand. ScoutFS uses its backend-specific I/O and
extent-move paths.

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

# Glacier mode
ScoutFS supports an offline file mode where the metadata is resident in the filesystem, but the data is not on local filesystem block devices. To retrieve the data, a stage request is issued to ScoutAM that will copy the data from the archive system back into the local filesystem.

When Glacier mode is enabled in the gateway, the following behavior is enabled:
```
GET object:    if file offline, return invalid object state

HEAD object:   if file offline, obj storage class is GLACIER
               if file offline and staging, header x-amz-restore: ongoing-request="true"
               if file offline and not staging, header x-amz-restore: ongoing-request="false"
               if file online, header x-amz-restore: ongoing-request="false", expiry-date="Fri, 2 Dec 2050 00:00:00 GMT"
               note: this expiry-date is not used but provided for client glacier compatibility

ListObjects:   if file offline, obj storage class is GLACIER

RestoreObject: sets batch stage request for file
```

# Limitations
The object listings will not traverse symlinks. An object GET on a symlink will get the file the symlink references, and an object DELETE will delete the symlink.

If the gateway is run as root, the only access permissions enforced are from the bucket and object ACLs.  The gateway user accounts are **not** mapped to local unix accounts.

If the gateway is run as a user, then the gateway will only be able to access/write files based on that user's permissions.

# Advanced details
## Temporary files
There are two cases where the gateway needs temporary storage. The first is for inflight object uploads (see Atomic actions below), and the second is for in progress multipart uploads.

While PUT and PUT part operation are in progress, the gateway will make use of temporary unnamed files with O_TMPFILE. The advantage of O_TMPFILE is that these are automatically removed by the filesystem when the file handle is closed if the gateway does not complete the upload.

The create multipart upload API will create the following directory:
```
<bucket>/.sgwtmp/multipart/<obj-hash>/<uploadid>
```
The `<obj-hash>` is a sha256 hash of the object name, and the `<uploadid>` is a uuid returned from the create multipart request. The parts are uploaded as files within this directory named by part id.

This allows multiple uploads in progress for the same object name (as supported by AWS S3), listing of all in progress multipart uploads, and listing of multipart upload parts.

The multipart uploads can be removed by the s3 client with the abort-multipart-upload API.

## Atomic actions
Since creating and writing to a file is not atomic, the posix backend uses temporary files to uphold the atomic semantics of an object PUT. The expected behavior of a client uploading two objects with the same name simultaneously is that the last object to complete uploading will be the resulting object in entirety.  Meaning that the object will not be some combination of writes from one and the other with the file. The file will be only the complete object uploaded by one of these sessions, whichever happened to be the last one to complete uploading. This is true for both object PUTs and multipart part PUTs. Since parts can be overwritten in the same way that objects can.

This is achieved using O_TMPFILE unnamed file handles. The object or part is written to the open file handle while the upload is in progress.  This allows simultaneous uploads of the same files because the gateway is writing to different file handles. Once the request is completely uploaded and successful so far, the open file handle is linked into the filesystem namespace as the appropriate name.  This linking is atomic and upholds the atomic upload semantics. If the request is not successful or if the gateway crashes, the filesystem automatically reclaims the storage space when the file handle is closed.
