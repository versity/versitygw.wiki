The Azure backend stores S3 objects within [Azure Blob Storage](https://azure.microsoft.com/en-us/products/storage/blobs).

🧪 The `azure` backend is currently experimental

# Command
```
versitygw [global options] azure [command options]
```

# Args
The gateway uses the official Azure SDK for access to Azure Blob Storage. This allows the gateway to automatically detect authentication  credentials and service URLs when running within an Azure instance. When running outside of an Azure instance, the following options can be used to supply authentication credentials to the gateway.

***
```
   --account value, -a value      azure account name
   --access-key value, -k value   azure account key
   --sas-token value, --st value  azure blob storage SAS token
   --url value, -u value          azure service URL
```
The authentication to Azure Blob Storage can use either `--access-key` or `--sas-token`. The storage account can be specified with `--account`. If `--url` is not specified, the default `https://<account>.blob.core.windows.net/` will be used.
***

# Testing
Microsoft provides a container for testing Azure endpoints locally called Azurite. See the [Azurite docs](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite?tabs=visual-studio%2Cblob-storage) for more information on using Azurite for blob storage testing. The versitygw project provides a docker file for quick setup and launch of both azurite and versitygw configured with azure backend. To run this, clone the git repo, and run the following in the top level directory:
```
make up-azurite
```
or the direct docker-compose command:
```
docker-compose -f tests/docker-compose.yml --env-file .env.dev --project-directory . up azurite azuritegw
```

# Metadata Storage

## Bucket Metadata

S3 bucket-level properties are stored as Azure container metadata. Each property is base64-encoded and stored under a reserved key:

| Metadata Key | Description |
|---|---|
| `Acl` | Bucket ACL |
| `Ownership` | Bucket ownership setting |
| `Tags` | Bucket tags (JSON) |
| `Policy` | Bucket policy (JSON) |
| `Cors` | CORS configuration (JSON) |
| `Bucketlock` | Object lock configuration (JSON) |

## Object Metadata

S3 object-level properties are stored as Azure blob metadata. Reserved keys used internally by the gateway are filtered out before being returned to S3 clients:

| Metadata Key | Description |
|---|---|
| `Objname` | The original S3 object key name (stored so it can be recovered when listing) |
| `Vgwexpires` | The `Expires` header value for the object |
| `Objectretention` | Object lock retention configuration |
| `Objectlegalhold` | Object legal hold status (`1` when held) |
| `Mpmetadata` | JSON-encoded part-offset table for multipart objects; used to serve ranged reads by part number |

All other blob metadata keys are treated as user-defined S3 object metadata and are passed through to S3 clients transparently.

# Multipart Upload Temporary Objects

When a multipart upload is initiated, the gateway creates a small placeholder blob in the `.sgwtmp/multipart/` namespace within the same container:

```
.sgwtmp/multipart/<uploadId>/<sha256(objectKey)>
```

This temporary blob holds the upload's metadata (content type, tagging, object lock settings, user metadata, etc.) for the duration of the upload. It is used to:

- Track that a multipart upload is in progress.
- Store per-upload metadata before the final blob is committed.
- Track zero-byte upload parts (Azure's `StageBlock` API rejects `Content-Length: 0`, so zero-byte parts are recorded in the `Zerobytesparts` metadata key on this blob instead of being staged).

When listing objects or checking whether a bucket is empty, blobs under `.sgwtmp/multipart/` are excluded automatically.

On `CompleteMultipartUpload`, the metadata is copied from the temporary blob to the final committed blob, `Zerobytesparts` is removed, and the temporary blob is deleted. On `AbortMultipartUpload`, the temporary blob and any staged blocks are deleted.