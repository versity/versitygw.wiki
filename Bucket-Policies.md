VersityGW supports bucket policies that follow the same JSON structure as AWS S3 bucket policies. The one element that differs is `Principal`: how an identity is named depends on the IAM backend — the **user account name** with the built-in IAM backends, an **AWS-style principal ARN** with the [standalone IAM service](./Standalone-IAM).

## Overview

A bucket policy is a resource-based access control policy attached to a bucket. It defines which users can perform which S3 actions on the bucket and its objects. Bucket policies complement user-level permissions and are evaluated alongside them.

Bucket policies in VersityGW support the standard S3 policy elements:

| Element | Description |
|---|---|
| `Version` | Policy language version. Use `"2012-10-17"`. |
| `Statement` | Array of permission statements. |
| `Sid` | Optional statement identifier. |
| `Effect` | `"Allow"` or `"Deny"`. |
| `Principal` | The identities the statement applies to — see [Principals](#principals). |
| `Action` | S3 action(s) to allow or deny. |
| `Resource` | The bucket or object ARN(s) the policy applies to. |
| `Condition` | Optional condition block that must hold for the statement to apply. Fully supported — see [Conditions](#conditions). |

## Principals

With the built-in IAM backends (`--iam-dir`, LDAP, Vault, FreeIPA, S3) principals are the **user account names** — for example, `"user1"` or `"alice"`. Those backends do not separate the account name from the access key ID, so the same string is both the principal and the credential the client signs with.

With the [standalone IAM service](./Standalone-IAM) principals are AWS-style ARNs, as in real S3, always scoped to that service's single fixed account `000000000000`. An access key ID is not accepted at all. The accepted forms are:

| Form | Matches |
|---|---|
| `*` | Everyone, including unauthenticated requests. Valid only on its own. |
| `arn:aws:iam::000000000000:user/<path><name>` | That user. The user's IAM path is part of its ARN, so the path-less form of a pathed user does not resolve. |
| `arn:aws:iam::000000000000:role/<name>` | Every session of that role, including sessions minted after the policy was written. |
| `arn:aws:sts::000000000000:assumed-role/<role>/<session>` | That one session. The role must exist; the session need not, but its name must satisfy the `RoleSessionName` grammar — 2-64 characters matching `^[\w+=,.@-]*$`. |
| `arn:aws:iam::000000000000:root`, or the bare account id `000000000000` | The account itself, as a delegation rather than a grant — see below. |

`PutBucketPolicy` rejects everything else with `MalformedPolicy` / `Invalid principal in policy` (HTTP 400): an access key ID (`AKIA…` or `ASIA…`), a bare user name, any wildcard inside an ARN (there is no pattern form of a principal), a group ARN, an ARN naming another account or another partition, an ARN carrying a region, a wrong-case name, and leading or trailing whitespace. Matching is literal string comparison — no case folding, no trimming, no wildcards within an ARN.

Two consequences follow from the identifier being an ARN rather than a credential: rotating or deleting an access key does not orphan a bucket policy, and a user with two access keys is still one principal. ACL grantees and the `--grant-*` flags of `put-bucket-acl` are the exception — they are still access key IDs, so rotating a key still orphans a grant, and a session credential can never be a grantee; see [Standalone IAM](./Standalone-IAM).

> [!IMPORTANT]
> The account-level forms — `arn:aws:iam::000000000000:root` and the bare `000000000000` — are not symmetric between `Allow` and `Deny`. In an `Allow` they only delegate to the account's own IAM: the statement grants nothing by itself, so a caller under it is authorized only if an identity policy independently allows the request. In a `Deny` they delegate nothing and deny every principal in the account outright, overriding any identity-policy `Allow`. This is the one case where a bucket-policy `Allow` is not independently sufficient.

Either form takes a single principal as a string or several as an array (the examples below use the built-in-backend form; substitute ARNs under standalone IAM):

```json
"Principal": "user1"
```

```json
"Principal": ["user1", "user2"]
```

To grant access to all users (including unauthenticated requests), use the wildcard:

```json
"Principal": "*"
```

The wildcard cannot be combined with named principals: `"Principal": ["*", "user1"]` is rejected with `Invalid principal in policy`.

## Resources

Resources are specified as S3 ARNs. Use the bucket name without an account ID or region:

- **Bucket-level actions** (e.g., `s3:ListBucket`): `"arn:aws:s3:::mybucket"`
- **Object-level actions** (e.g., `s3:GetObject`): `"arn:aws:s3:::mybucket/*"`

You can target a specific prefix within a bucket:

```json
"Resource": "arn:aws:s3:::mybucket/logs/*"
```

## Example Policy

The following policy grants `user1` and `user2` read-only access to `mybucket`, including the ability to list the bucket and its multipart uploads and to read objects and their metadata:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyS3Access",
      "Effect": "Allow",
      "Principal": [
        "user1",
        "user2"
      ],
      "Action": [
        "s3:GetObject",
        "s3:GetObjectAttributes",
        "s3:GetObjectRetention",
        "s3:GetObjectTagging",
        "s3:ListBucket",
        "s3:ListBucketMultipartUploads",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": [
        "arn:aws:s3:::mybucket",
        "arn:aws:s3:::mybucket/*"
      ]
    }
  ]
}
```

> **Note:** The `Resource` array should include both the bucket ARN (for bucket-level actions such as `s3:ListBucket`) and the object wildcard ARN (for object-level actions such as `s3:GetObject`). A policy that only lists `arn:aws:s3:::mybucket/*` will not permit `s3:ListBucket`.

## Setting a Bucket Policy with the AWS CLI

Save your policy to a JSON file (e.g., `policy.json`), then use the `put-bucket-policy` command. Point the CLI at your VersityGW endpoint using `--endpoint-url`.

```bash
aws s3api put-bucket-policy \
  --endpoint-url https://your-versitygw-host:7070 \
  --bucket mybucket \
  --policy file://policy.json
```

### Retrieving the Current Policy

```bash
aws s3api get-bucket-policy \
  --endpoint-url https://your-versitygw-host:7070 \
  --bucket mybucket
```

### Deleting the Policy

```bash
aws s3api delete-bucket-policy \
  --endpoint-url https://your-versitygw-host:7070 \
  --bucket mybucket
```

## Deny Example

You can explicitly deny access to a specific user regardless of other permissions. The following policy denies `baduser` all access to the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyBadUser",
      "Effect": "Deny",
      "Principal": "baduser",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::mybucket",
        "arn:aws:s3:::mybucket/*"
      ]
    }
  ]
}
```

> **Note:** An explicit `Deny` always overrides an `Allow`, even if another statement grants the user access.

> **Note:** With the [standalone IAM service](./Standalone-IAM) the bucket policy is one of several sources — an explicit `Deny` anywhere wins, an `Allow` from either source suffices, and a session policy can only narrow. See [Identity Policies](./IAM-Policies).

## Conditions

`Condition` is fully supported and uses the same engine as identity policies — the operator set, `IfExists`, the `ForAllValues:` / `ForAnyValue:` qualifiers, absence semantics and wildcards are identical. [Policy Conditions](./Policy-Conditions) is the reference. Three things are specific to bucket policies:

- Condition keys are validated when the policy is written, against a fixed catalogue, so a typo is rejected with `MalformedPolicy` instead of being silently ignored. Identity-policy keys are not checked this way.
- `aws:PrincipalArn`, `aws:username`, `aws:userid` and `aws:MultiFactorAuthAge` pass that write-time validation but are never populated at request time, so a positive operator on them never matches and a negated one matches everybody. Scope by `Principal`, or put the condition in an [identity policy](./IAM-Policies).
- A policy that omits `Version` defaults to `2008-10-17`, which disables `${…}` policy-variable substitution.

## Supported Actions

VersityGW supports the standard S3 policy actions. Common examples include:

| Action | Description |
|---|---|
| `s3:GetObject` | Download objects |
| `s3:PutObject` | Upload objects |
| `s3:DeleteObject` | Delete objects |
| `s3:DeleteObjectVersion` | Delete a specific object version — a delete naming a `versionId` is authorized against this, not `s3:DeleteObject` |
| `s3:ListBucket` | List objects in a bucket |
| `s3:GetBucketPolicy` | Read the bucket policy |
| `s3:PutBucketPolicy` | Write the bucket policy |
| `s3:DeleteBucketPolicy` | Delete the bucket policy |
| `s3:GetObjectTagging` | Read object tags |
| `s3:PutObjectTagging` | Write object tags |
| `s3:GetObjectRetention` | Read object retention settings |
| `s3:PutObjectRetention` | Write object retention settings |
| `s3:ListBucketMultipartUploads` | List in-progress multipart uploads |
| `s3:ListMultipartUploadParts` | List parts of a multipart upload |
| `s3:AbortMultipartUpload` | Abort a multipart upload |
| `s3:*` | All S3 actions |

`s3:ListAllMyBuckets` is not valid here — `PutBucketPolicy` rejects it with `MalformedPolicy` / `Policy has invalid action`. `ListBuckets` names no bucket, so only an [identity policy](./IAM-Policies) can grant it.

## See Also

- [Multi-Tenant/IAM](./Multi-Tenant)
- [Identity Policies](./IAM-Policies)
- [Policy Conditions](./Policy-Conditions)
- [Standalone IAM Service](./Standalone-IAM)
- [Differences from AWS S3](./Differences-from-AWS-S3)
