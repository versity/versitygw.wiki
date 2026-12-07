The S3 backend proxies requests to another S3 endpoint. VersityGW still
authenticates and authorizes frontend requests through its own IAM. It
does not forward the caller's credentials to the backend.

## Example Command Invocation
```
./versitygw --access rootuser --secret rootpass s3 --access backenduser --secret backendpass --endpoint http://my.s3server.com
```

The `--access` and `--secret` after `s3` configure backend credentials;
those before `s3` configure the gateway root account.

## S3 Service Compatibility
VersityGW validates incoming requests and builds new requests to the upstream
service. The upstream must support the operations the gateway forwards.
For example, a service that does not allow `CreateBucket` cannot create
buckets through the gateway.

## Command
```
versitygw [global options] s3 [command options]
```

## Args
```
   --access value, -a value        s3 proxy server access key id [$VGW_S3_ACCESS_KEY]
   --secret value, -s value        s3 proxy server secret access key [$VGW_S3_SECRET_KEY]
   --endpoint value                s3 service endpoint, default AWS if not specified [$VGW_S3_ENDPOINT]
   --region value                  s3 service region, default 'us-east-1' if not specified (default: "us-east-1") [$VGW_S3_REGION]
   --meta-bucket value             upstream bucket for gateway ACLs, policies, CORS and website settings [$VGW_S3_META_BUCKET]
   --anonymous-credentials         force anonymous credentials instead of AWS default credential chain (default: false) [$VGW_S3_ANONYMOUS_CREDENTIALS]
   --disable-checksum              use UNSIGNED-PAYLOAD instead of computing a SigV4 payload hash (default: false) [$VGW_S3_DISABLE_CHECKSUM]
   --disable-data-integrity-check  calculate upstream request checksums only when required or explicitly requested (default: false) [$VGW_S3_DISABLE_DATA_INTEGRITY_CHECK]
   --ssl-skip-verify               skip ssl cert verification for s3 service (default: false) [$VGW_S3_SSL_SKIP_VERIFY]
   --use-path-style                use path style addressing for s3 proxy (default: false) [$VGW_S3_USE_PATH_STYLE]
   --debug                         output extra debug tracing (default: false) [$VGW_S3_DEBUG]
   --gcs-compatibility             enable GCS S3 compatibility mode (default: false) [$VGW_S3_GCS_COMPATIBILITY]
   --help, -h                show help
```

### Backend credentials

- To use static credentials, set both `--access` and `--secret`. Supplying
  only one is an error.
- With neither set, the AWS SDK uses its default credential chain, which can
  load credentials from the environment, shared AWS configuration, or a
  workload role.
- `--anonymous-credentials` sends unsigned requests without using the
  credential chain. It cannot be combined with `--access` or `--secret`,
  and the upstream must allow anonymous access for the requested operations.

### Endpoint and signing options

- `--region` selects the upstream signing region, independently of the
  gateway's global `--region`. It defaults to `us-east-1`.
- `--use-path-style` applies when `--endpoint` is set. Otherwise the
  endpoint and addressing style follow the AWS SDK configuration.
- `--ssl-skip-verify` disables TLS certificate verification for upstream
  connections. Prefer a trusted certificate.
- `--gcs-compatibility` keeps `Accept-Encoding` out of SigV4 signed headers
  while still sending it to Google Cloud Storage, which rewrites that
  header and can otherwise reject the signature.


## Metadata Bucket

The `--meta-bucket` option designates a pre-existing upstream bucket for
settings managed by VersityGW separately from any native upstream settings.

### What is stored

Each piece of metadata is stored as a separate object whose key is formed from a fixed prefix and the name of the bucket it belongs to:

| Object key pattern | Contents |
|--------------------|----------|
| `vgw-meta-acl-<bucket>` | JSON-encoded ACL for the named bucket |
| `vgw-meta-policy-<bucket>` | JSON-encoded bucket policy for the named bucket |
| `vgw-meta-cors-<bucket>` | XML CORS configuration for the named bucket |
| `vgw-meta-website-<bucket>` | XML website configuration for the named bucket |

### Why it is needed

These settings apply to requests through VersityGW; they do not change
the upstream bucket's own ACL, policy, CORS, or website settings.

### Behaviour when not configured

The meta bucket is optional. When `--meta-bucket` is not set:
* Bucket ACL reads return an empty grant list.
* Bucket policy reads return `NoSuchBucketPolicy`.
* CORS configuration reads return `NoSuchCORSConfiguration`.
* Website configuration reads return `NoSuchWebsiteConfiguration`.

Put requests for these settings can succeed without storing anything.
`ListBuckets` still requires gateway authorization, but the backend does
not filter the upstream results by ownership or bucket access without a
metadata bucket, regardless of `--list-buckets-scope`.

### Access controls

The meta bucket is hidden from `ListBuckets`, and S3 object reads and
writes targeting it through the gateway are denied. Use a dedicated,
private upstream bucket and do not give clients direct access to it.

## IAM Compatibility Notes
Frontend accounts use the [configured IAM service](./Multi-Tenant). The
proxy uses the same backend credential configuration for every frontend
account.

The [Standalone IAM Service](./Standalone-IAM) also works with this backend. Note that under it every bucket is owned by the root account and bucket ownership cannot be reassigned — access is decided by identity and bucket policy instead.

## Use Cases
* The original use case was for a performance comparison of direct S3 access vs through the gateway with a client side benchmark utility.
* Another use case might be for local gateway account management with a single backend storage system account. This setup lets the main administrator access all the stored data, while allowing multiple users to securely access and use the data through the gateway.

## Data Integrity Compatibility
AWS introduced new data integrity protections, and made this the default behavior is AWS supported client SDKs (including the Go SDK that versitygw makes use of when connecting to backend S3 services). See the blog post announcement here: [https://aws.amazon.com/blogs/aws/introducing-default-data-integrity-protections-for-new-objects-in-amazon-s3/](https://aws.amazon.com/blogs/aws/introducing-default-data-integrity-protections-for-new-objects-in-amazon-s3/). This may not be compatible with S3 servers that do not yet support this feature. In this case you may see errors similar to the following:

https (backend):
```
SDK 2025/03/01 18:23:40 DEBUG request failed with unretryable error https response error StatusCode: 400, RequestID: ac150022:18fc90c5a22:f12cf:4, HostID: 589643e4d6ff0296065ad187ee47787ca9cc70eae5cf0091e2d2e9298b1aa2d1, api error XAmzContentSHA256Mismatch: The Content-SHA256 you specified did not match what we received
```
http (backend):
```
SDK 2025/03/01 18:25:11 DEBUG request failed with unretryable error compute input header checksum failed, unseekable stream is not supported without TLS and trailing checksum
2025/03/01 18:25:11 Internal Error, operation error S3: PutObject, compute input header checksum failed, unseekable stream is not supported without TLS and trailing checksum
```
To stop the SDK from adding optional request checksums, set
`--disable-data-integrity-check` (`VGW_S3_DISABLE_DATA_INTEGRITY_CHECK`) or
the AWS SDK environment variable:
```
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

SDK checksums that an operation requires or explicitly requests can still
be calculated. This setting changes upstream requests, not checksum
validation on the gateway's frontend.

`--disable-checksum` is separate: it configures the signer to use
`UNSIGNED-PAYLOAD` rather than compute a SigV4 SHA-256 payload hash.
It does not disable the SDK's request-checksum handling for uploads or
make the entire request unsigned.