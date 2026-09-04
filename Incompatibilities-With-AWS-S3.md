This section documents key incompatibilities between **versitygw** and **AWS S3**. Most of these differences relate to **legacy AWS S3 behaviors** that versitygw does not currently implement and may not implement unless there is a strong use case or community demand. The IAM and STS section further down covers the [standalone IAM service](./Standalone-IAM), whose API surface is a deliberate subset of AWS IAM.

## `BucketAlreadyOwnedByYou` behavior in `us-east-1`

**AWS S3 behavior (legacy):** In most regions, attempting to create a bucket that already exists and is owned by you returns the `BucketAlreadyOwnedByYou` error. In **`us-east-1`**, AWS S3 historically behaves differently: recreating an existing bucket you already own can return **`200 OK`** and may reset the bucket ACLs (legacy compatibility behavior).

**Versitygw behavior:** versitygw does **not** implement the special-case legacy behavior for `us-east-1`. Attempting to create a bucket that already exists and is owned by the same account returns **`BucketAlreadyOwnedByYou`** (error) in `us-east-1` as well.

**Reference:** [AWS docs](https://docs.aws.amazon.com/AmazonS3/latest/API/ErrorResponses.html)

## Bucket ACLs

Bucket ACLs are supported, but their behavior differs from AWS S3 in some cases. The details are documented here:

- [Differences from AWS S3](https://github.com/versity/versitygw/wiki/Differences-from-AWS-S3)

**Recommendation:** Prefer bucket policies for all bucket- and object-level access control requirements, and treat ACL support as compatibility-oriented rather than a primary access control model.

## Object ACLs

**AWS S3 behavior:** AWS S3 supports **object ACLs**, allowing permissions to be applied per-object (in addition to bucket policies, IAM, etc.).

**Versitygw behavior:** versitygw currently does **not** support **object ACLs**. Any ACL-like behavior is effectively managed at the **bucket level**, and bucket-level permissions apply across objects within that bucket.

**Impact / notes:**

- Object ACL headers are ignored for incoming requests.
- Use bucket policies / bucket ACLs(less recommended) instead of object ACLs.

## AWS Signature Version 2 (SigV2) Authentication

**AWS S3 behavior:** AWS S3 historically supported both **Signature Version 2 (SigV2)** and **Signature Version 4 (SigV4)** for request authentication. SigV2 is a legacy authentication scheme.

**Versitygw behavior:** versitygw does **not** support **AWS Signature Version 2 (SigV2)**. Only **Signature Version 4 (SigV4)** is supported for authenticating requests.

**Impact / notes:**

- Clients configured to use SigV2 will receive the following error:
  - HTTP `400 Bad Request` with error code `InvalidRequest` and message: *"The authorization mechanism you have provided is not supported. Please use AWS4-HMAC-SHA256."*
- Ensure your S3 client or SDK is configured to use **SigV4** (this is the default in all modern AWS SDKs).
- AWS itself deprecated SigV2 support for new regions and many services; all current AWS SDKs default to SigV4.

**Reference:** [AWS SigV4 documentation](https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html)

## Standalone IAM: unsupported AWS IAM and STS surface

**AWS behavior:** AWS IAM has managed policies, groups, permissions boundaries and service-linked roles; AWS STS has the full `AssumeRole` family; and every AWS account has its own account id, which is what cross-account access is named against.

**Versitygw behavior:** the [standalone IAM service](./Standalone-IAM) supports **inline policies only** — `PutUserPolicy`, `GetUserPolicy`, `DeleteUserPolicy`, `ListUserPolicies` and the matching role actions — implements just two STS actions, and is a single-account system in which every ARN is scoped to the account id **`000000000000`**. The built-in IAM backends (`--iam-dir`, LDAP, Vault, FreeIPA, S3) have no identity policies at all.

**Impact / notes:**

- There are no managed policies, policy ARNs, policy versions, IAM groups, permissions boundaries or service-linked roles. Share permissions by having users assume a common role rather than by grouping them; inline policies are size-capped per user and per role, and `AssumeRoleWithWebIdentity` rejects a managed session policy outright — passing `PolicyArns` returns `InvalidInput` / *"PolicyArns is not supported by this implementation."* Pass an inline document in the `Policy` parameter instead. See [IAM API Reference](./IAM-API).
- Only **`AssumeRoleWithWebIdentity`** and **`GetCallerIdentity`** are implemented on STS, served from the same endpoint as the IAM API at `Version=2011-06-15`. An OIDC token exchanged through `AssumeRoleWithWebIdentity` is the only route to temporary credentials: there is no way to trade long-term credentials for a session, so `GetSessionToken` and `GetFederationToken` have no substitute. See [STS & Web Identity](./STS-Web-Identity).
- The two unimplemented-action failures do not look alike. An IAM action that does not exist returns `InvalidAction` / *"Could not find operation `<Action>` for version 2010-05-08"*. An STS action that does not exist normally fails one step earlier, at signature verification, with `SignatureDoesNotMatch` / *"Credential should be scoped to correct service: 'iam'."* — an AWS SDK scopes an `sts` request's credential to the service `sts`, which this endpoint accepts only for the two implemented actions. See [IAM API Reference](./IAM-API).
- Cross-account policies, resource sharing between accounts, and organization condition keys such as `aws:PrincipalOrgID` have no meaning and are never populated; `aws:PrincipalAccount` is always `000000000000`. There is exactly one root credential, configured on the service itself: it is not an IAM user and does not appear in `ListUsers`.
- Every bucket is owned by the gateway's root account, `ListBuckets` is unfiltered for any caller granted `s3:ListAllMyBuckets`, and `ChangeBucketOwner` and the admin API's user-management calls return `XAdminMethodNotSupported` (HTTP 501). See [Standalone IAM Service](./Standalone-IAM).

## Non-AWS Error Codes (POSIX/ScoutFS Backend)

versitygw defines several error codes that have no equivalent in the AWS S3 API. These are returned exclusively by the POSIX (and ScoutFS) backend when filesystem-level conditions arise that have no direct S3 analogue. S3 clients that inspect error codes may need to handle these explicitly.

| Error Code | HTTP Status | Description | When returned |
|---|---|---|---|
| `ExistingObjectIsDirectory` | `409 Conflict` | The target key maps to a path that already exists as a directory in the filesystem. | `PutObject` or `CopyObject` where the object key matches an existing directory. |
| `ObjectParentIsFile` | `409 Conflict` | A path component in the object key already exists as a regular file, so the required parent directory cannot be created. | `PutObject` or `CopyObject` where an intermediate path component in the key exists as a file rather than a directory. |
| `DirectoryObjectContainsData` | `400 Bad Request` | An object key ending in `/` (directory object) was submitted with a non-zero content body, or a multipart upload was initiated for a key ending in `/`. | `PutObject` with a trailing `/` key and a non-zero `Content-Length`, or `CreateMultipartUpload` with a trailing `/` key. |
| `ErrDirectoryNotEmpty` | `400 Bad Request` | Attempted to delete a directory object that still has children beneath it in the filesystem. | `DeleteObject` on a key that maps to a non-empty directory. |
| `QuotaExceeded` | `403 Forbidden` | The filesystem user quota has been exceeded (`EDQUOT`). | Write operations (`PutObject`, `UploadPart`, `UploadPartCopy`, `CompleteMultipartUpload`) when the filesystem reports a quota violation. |
| `InsufficientStorage` | `507 Insufficient Storage` | The underlying filesystem has no space remaining (`ENOSPC`). | Write operations (`PutObject`, `UploadPart`, `UploadPartCopy`, `CompleteMultipartUpload`) or metadata writes when the filesystem is full. |
| `VersioningNotConfigured` | `501 Not Implemented` | A versioning-related API was called but the gateway was started without the `--versioning-dir` option. | `PutBucketVersioning`, `GetBucketVersioning`, or `ListObjectVersions` when versioning support has not been configured. |
| `AccessControlListNotSupported` | `400 Bad Request` | ACL operations are disabled at the gateway level via the `--disable-acl` flag. | `PutBucketAcl` when the gateway is running with `--disable-acl`. |

## See Also

- [Differences from AWS S3](./Differences-from-AWS-S3)
- [Standalone IAM Service](./Standalone-IAM)
- [IAM API Reference](./IAM-API)
