# POSIX Metadata Storage Options

_These alternative metadata storage options are currently experimental and not tested as well as the default xattr options_

By default for POSIX backend, metadata is stored using extended attributes (xattrs). However, on filesystems that do not support xattrs, there are alternative options:

```
   --sidecar value         use provided sidecar directory to store metadata [$VGW_META_SIDECAR]
   --nometa                disable metadata storage (default: false) [$VGW_META_NONE]
```

## SideCar Metadata

Sidecar metadata , enabled with `--sidecar <dir>`, stores bucket and object metadata/tags within a specified directory. This directory does not have to be within the same filesystem as the object data. The namespace within the sidecar directory mimics the primary namespace, except all directories and objects are created as directories with a "meta" directory below and metadata stored in files named by attribute name.

For example, if the following gateway options are used:
```
versitygw -a test -s test posix --sidecar /tmp/sidecar /tmp/gw
```

Now create a bucket and upload a file:
```
aws s3 mb s3://bucket
aws s3 cp file s3://bucket/dir/file
```

The primary namespace reflects the data that was uploaded:
```
% find /tmp/gw 
/tmp/gw
/tmp/gw/bucket
/tmp/gw/bucket/.sgwtmp
/tmp/gw/bucket/dir
/tmp/gw/bucket/dir/file
```

And the sidecar directory has a similar namespace with the metadata attributes below:
```
 % find /tmp/sidecar 
/tmp/sidecar
/tmp/sidecar/bucket
/tmp/sidecar/bucket/meta
/tmp/sidecar/bucket/meta/ownership
/tmp/sidecar/bucket/meta/acl
/tmp/sidecar/bucket/dir
/tmp/sidecar/bucket/dir/file
/tmp/sidecar/bucket/dir/file/meta
/tmp/sidecar/bucket/dir/file/meta/checksums
/tmp/sidecar/bucket/dir/file/meta/etag
```

The metadata is only maintained and kept consistent with data access through the gateway. Any workflow access outside of the gateway may result in out of date metadata.  For example, if you upload an object through the gateway, the etag is stored within the "etag" metadata file within the sidecar directory. If another process outside of the gateway access modifies the data file directly, the etag would not be updated and the etag would still reflect the status of the original file. Similarly if an object is uploaded with metadata, and an outside process later removes the resulting file and creates a new file with the same name, the gateway would continue to associate the metadata of the original object with this new version of the file. Metadata will only be removed with workflow access through the gateway. If an outside process removes a file, there will still be orphaned metadata below the sidecar directory that will not be automatically removed by the gateway.

Note: It is currently awkward that the "meta" directory can conflict with path components named "meta" within object names. This can result in unexpected upload errors from the client. Continuing the example above:
```
% aws s3 cp file s3://bucket/dir/file/meta/checksums     
upload failed: ./file to s3://bucket/dir/file/meta/checksums An error occurred (ObjectParentIsFile) when calling the PutObject operation: Object parent already exists as a file.
```
and
```
% aws s3 cp file s3://bucket/dir/file/meta/checksums/file
upload failed: ./file to s3://bucket/dir/file/meta/checksums/file An error occurred (ObjectParentIsFile) when calling the PutObject operation: Object parent already exists as a file.
```
So we may need to change the meta container to something that is unable to conflict with the primary namespace.

## No Metadata
The `--nometa` option disables all metadata storage completely. This is generally only useful when hosting pre-existing datasets that would not already contain gateway metadata in a read-only mode. Since there is no existing metadata and no need to write new metadata if the data is intended to be read-only, this option can remove the xattr requirement on the existing dataset.

Note: This read only requirement is for bucket access/management as well. There is no support for adding bucket policies or ACLs when `--nometa` is selected since these are stored as metadata.