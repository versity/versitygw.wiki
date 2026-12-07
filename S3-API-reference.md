VersityGW implements the commonly used S3 bucket, object, multipart,
authorization, tagging, object-lock, CORS, and website APIs. The current AWS
operation reference is available at
[Amazon S3 API Operations](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Operations_Amazon_Simple_Storage_Service.html).

This page summarizes which operation families are implemented by each
VersityGW backend. It describes API availability, not exact behavioral
parity with AWS. See [AWS S3 Incompatibilities](./Incompatibilities-With-AWS-S3)
for protocol and error-response differences.

## Compatibility matrix

| API family | Representative operations | POSIX | ScoutFS | Azure Blob | S3 proxy | Plugin |
|---|---|---|---|---|---|---|
| Bucket lifecycle and listing | `CreateBucket`, `HeadBucket`, `DeleteBucket`, `ListBuckets`, `GetBucketLocation` | Yes | Yes | Yes | Yes | Implementation-defined |
| Object read, write, and listing | `PutObject`, `GetObject`, `HeadObject`, `DeleteObject`, `DeleteObjects`, `ListObjects`, `ListObjectsV2`, `GetObjectAttributes` | Yes | Yes | Yes | Yes | Implementation-defined |
| Object copy | `CopyObject` | Yes | Yes | Yes | Yes | Implementation-defined |
| Multipart upload | `CreateMultipartUpload`, `UploadPart`, `ListParts`, `ListMultipartUploads`, `CompleteMultipartUpload`, `AbortMultipartUpload` | Yes | Yes | Yes | Yes | Implementation-defined |
| Multipart part read | `GetPart` | Yes | Yes | Completed uploads only | Yes | Implementation-defined |
| Multipart copy | `UploadPartCopy` | Yes | Yes | Conditional | Yes | Implementation-defined |
| Bucket ACLs | `GetBucketAcl`, `PutBucketAcl` | Yes | Yes | Yes | Yes | Implementation-defined |
| Object ACLs | `GetObjectAcl`, `PutObjectAcl` | No | No | No | No | Implementation-defined |
| Bucket policies | `GetBucketPolicy`, `PutBucketPolicy`, `DeleteBucketPolicy` | Yes | Yes | Yes | Yes | Implementation-defined |
| Bucket ownership controls | `GetBucketOwnershipControls`, `PutBucketOwnershipControls`, `DeleteBucketOwnershipControls` | Yes | Yes | Yes | Yes | Implementation-defined |
| Bucket tagging | `GetBucketTagging`, `PutBucketTagging`, `DeleteBucketTagging` | Yes | Yes | Yes | No | Implementation-defined |
| Object tagging | `GetObjectTagging`, `PutObjectTagging`, `DeleteObjectTagging` | Yes | Yes | Yes | Yes | Implementation-defined |
| Bucket CORS configuration | `GetBucketCors`, `PutBucketCors`, `DeleteBucketCors` | Yes | Yes | Yes | Yes | Implementation-defined |
| Static website configuration and serving | `GetBucketWebsite`, `PutBucketWebsite`, `DeleteBucketWebsite` | Yes | Yes | Yes | Yes | Implementation-defined |
| Versioning | `GetBucketVersioning`, `PutBucketVersioning`, `ListObjectVersions`, version-aware object operations | Conditional | Conditional | No | Yes | Implementation-defined |
| Object Lock | `GetObjectLockConfiguration`, `PutObjectLockConfiguration`, retention and legal-hold operations | Conditional | Conditional | Yes | Yes | Implementation-defined |
| Archive restore | `RestoreObject` | No | Conditional | No | No | Implementation-defined |
| S3 Select | `SelectObjectContent` | No | No | No | No | Implementation-defined |

### Matrix notes

- **Yes** means the backend implements the corresponding
  `backend.Backend` methods. Individual headers, XML fields, limits, or edge
  cases may still differ from AWS.
- **No** means the frontend recognizes the request, but that backend returns
  an S3 `NotImplemented` response.
- **Conditional** means additional configuration or infrastructure is
  required:
  - POSIX and ScoutFS versioning requires `--versioning-dir`.
  - POSIX and ScoutFS Object Lock requires an enabled
    `--object-lock-mode`.
  - ScoutFS `RestoreObject` requires `--glacier` and ScoutAM integration.
  - Azure `UploadPartCopy` uses `StageBlockFromURL`; some Azurite releases do
    not implement it, and this operation has no streamed fallback.
- The S3 proxy adapter implements the entries marked **Yes**, but the target
  S3 service can still reject an operation it does not support. Proxy
  behavior is therefore bounded by both this matrix and the target service.
- Plugin support is determined by the plugin's implementation of
  `backend.Backend`. Methods inherited from `backend.BackendUnsupported`
  return `NotImplemented`.
- Setting global `--disable-acl` changes ACL behavior for every backend.
  ACL headers are ignored and `PutBucketAcl` returns
  `AccessControlListNotSupported`.
- Static website configuration uses signed S3 API calls; website content is
  served through the separate listener configured with `--website`. See
  [Static Website Hosting](./Static-Website-Hosting).

## GetPart

Use `GET /<bucket>/<key>?uploadId=<id>&partNumber=<number>` to read a
single part by its upload ID. This is distinct from `GetObject` with
`partNumber` but no `uploadId`. `GetPart` supports a byte `Range` relative
to the part and optional `x-amz-checksum-mode: ENABLED`. It rejects
`versionId`, response-header overrides, conditional read headers and
encryption headers (including SSE-C).

The read requires `s3:GetObject`, or `s3:GetObjectVersion` when the
upload has a non-null version ID. In-progress uploads also
require `s3:GetIncompleteUpload`. POSIX and ScoutFS can read in-progress
and completed parts; Azure does not expose uncommitted blocks and
returns `NotImplemented` for in-progress parts. The S3 proxy forwards
the request to its upstream.

## SSE-C

Server-side encryption with customer-provided keys (SSE-C) is not
implemented by POSIX, ScoutFS or Azure Blob; these backends return
`NotImplemented` for otherwise valid SSE-C requests. The S3 proxy forwards
SSE-C on supported operations to an upstream that supports it; plugins
determine their own backend support.

On operations that accept SSE-C, supply all three values: the `AES256`
customer algorithm, a base64-encoded 32-byte customer key, and the
base64-encoded MD5 digest of that key. Copy operations use separate
customer-key headers for the source and destination as applicable.
SSE-C cannot be combined with another server-side encryption method on
the same destination. The gateway requires HTTPS by default;
`--disable-sse-c-tls-enforcement` (`VGW_DISABLE_SSE_C_TLS_ENFORCEMENT`)
permits plaintext HTTP but does not add backend support. Do not use
that override on untrusted networks.

## Recognized but not implemented

VersityGW registers routes for the following AWS bucket-configuration
families so requests receive a normal S3 `NotImplemented` response, but none
of the built-in backends currently implements them:

| API family | Operations |
|---|---|
| Analytics | Put, get, list, and delete bucket analytics configurations |
| Default bucket encryption | Put, get, and delete bucket encryption |
| Intelligent-Tiering | Put, get, list, and delete bucket Intelligent-Tiering configurations |
| Inventory | Put, get, list, and delete bucket inventory configurations |
| Lifecycle | Put, get, and delete bucket lifecycle configuration |
| Server access logging configuration | Put and get bucket logging |
| Requester Pays | Put and get bucket request payment |
| CloudWatch request metrics configuration | Put, get, list, and delete bucket metrics configurations |
| Replication | Put, get, and delete bucket replication |
| Public access block | Put, get, and delete public access block |
| AWS bucket notification configuration | Put and get bucket notification configuration |
| Transfer acceleration | Put and get bucket accelerate configuration |
| S3 Select | `SelectObjectContent` |

The unsupported AWS bucket notification API is separate from VersityGW's
[Event Notifications](./Events-Notifications), which are configured on the
gateway and can publish to Kafka, NATS, RabbitMQ, or a webhook.

## Related documentation

- [AWS S3 Incompatibilities](./Incompatibilities-With-AWS-S3)
- [POSIX Backend](./POSIX-Backend)
- [ScoutFS Backend](./ScoutFS-Backend)
- [Azure Blob Backend](./AzureBlob-Backend)
- [S3 Proxy Backend](./S3-Backend)
- [Plugin Backend](./Plugin-Backend)
