This page describes how **versitygw** differs from AWS S3 and AWS IAM in everyday use.

> [!NOTE]
> Several of the differences below depend on the IAM backend. The built-in backends (`--iam-dir`, LDAP, Vault, FreeIPA, S3) use the single-identifier account model described here; the [standalone IAM service](./Standalone-IAM) serves a subset of the AWS IAM Query API instead, with separate user names, access keys, roles and inline identity policies.

## User creation/management/deletion

* Listing users is done by the **versitygw** **admin** tool as opposed to `aws iam list-users`.  With standalone IAM it is the other way round: `aws iam list-users` is a supported action, and the **admin** user commands return `XAdminMethodNotSupported` (HTTP 501) — see [Standalone IAM](./Standalone-IAM).
* User (IAM) policies are not used.  If, for example, granting an account with **user** permissions access to certain files in a bucket that the user does not own, only the bucket policy or ACLs needs to be changed to allow the user access.  Standalone IAM adds inline identity policies on users and roles, enforced on every request alongside the bucket policy — see [Identity Policies](./IAM-Policies).
* It is unnecessary to delete user fields such as access keys before deleting the user.  Standalone IAM follows AWS here: `DeleteUser` fails with `DeleteConflict` (HTTP 409) until the user's inline policies and then its access keys have been removed.
* The addition of the ID and password is required for user creation, and so running the `aws iam create-access-key` command isn't necessary to provide a key ID and password (or secret key) to be able to access buckets with the **aws** **s3** and **s3api** tools.  Also, there are not separate usernames and access key IDs, and only a single username which corresponds to both is used.  Standalone IAM does separate them: `aws iam create-user` creates a user with no credential at all, and `aws iam create-access-key` then mints the `AKIA…` key id and its secret.
* Since a single username is used, the IAM access key ID change propagation delay isn't a concern, so no wait time is needed between IAM changes and policy/ACL additions or changes.  Standalone IAM has no propagation delay either, for a different reason: the gateway does not cache its lookups and the `--iam-cache-*` options do not apply to it, so creating, deactivating or deleting a key takes effect on the very next S3 request.

## Policies

* Bucket policies are supported in every configuration — see [Bucket Policies](./Bucket-Policies).
* Identity (IAM user and role) policies exist **only** with the [standalone IAM service](./Standalone-IAM), as inline policies written with `PutUserPolicy` and `PutRolePolicy`.  The built-in backends have no identity-policy layer at all; with them, access is decided by the bucket policy and the ACLs alone.  See [Identity Policies](./IAM-Policies).
* There are no managed policies, groups, permissions boundaries or policy versions in any configuration — inline policies only.
* The **Condition** property **is** supported, in both bucket policies and identity policies, with one shared evaluation engine.  The available condition keys and the write-time validation differ between the two — see [Policy Conditions](./Policy-Conditions).
* Policies do not affect the **root** account or accounts holding the **admin** role: both bypass policy and ACL evaluation entirely.  Two things are not bypassed — `--readonly` blocks write operations for everyone, root and admin included, and it is checked _before_ the bypass; and object locks still apply.
* Bucket-policy **Principal** values are not AWS IAM ARNs with the built-in backends: they are the user account names, which are also the access key IDs.  An ARN there is matched literally against an access key, so `PutBucketPolicy` rejects it with `MalformedPolicy`.  With the standalone IAM service a principal *is* a real ARN, as in AWS, with three differences: every ARN is scoped to the single fixed account `000000000000`, no wildcard may appear inside an ARN, and the account root ARN or the bare account id delegates to the account under `Allow` rather than granting anything.  The accepted and rejected forms are tabulated in [Bucket Policies](./Bucket-Policies).  Identity-policy `Resource` values and trust-policy `Principal` values are always real ARNs.
* There are 2 main supported structures for **Principal**:

```json
"Principal": "user1_access_key_id"
```

or

```json
"Principal": {
  "AWS": "user1_access_key_id"
}
```

Either form also accepts an array of identifiers, and under standalone IAM each entry is a principal ARN rather than an access key id.  Each entry is one whole principal: a single string holding several comma-separated ids is treated as one literal identifier and matches nobody.

## IAM and STS

The [standalone IAM service](./Standalone-IAM) serves the AWS IAM Query API (`Version=2010-05-08`) and three STS actions (`Version=2011-06-15`) from its own endpoint, so ordinary `aws iam` and `aws sts` clients work against it. It implements a deliberate subset covering users, access keys, inline user and role policies, roles and their trust policies, entity tags, and OpenID Connect providers. See [IAM API Reference](./IAM-API) and [STS & Web Identity](./STS-Web-Identity).

Where it diverges from AWS IAM:

| Area | AWS | versitygw standalone IAM |
|---|---|---|
| Accounts | many, each with its own 12-digit account id | exactly one, always `000000000000`; every ARN is scoped to it, `aws:PrincipalAccount` is always that value, and cross-account and organization keys such as `aws:PrincipalOrgID` are never populated |
| STS | the `AssumeRole`, `GetSessionToken` and `GetFederationToken` family | `AssumeRole`, `AssumeRoleWithWebIdentity` and `GetCallerIdentity` |
| Session tags | `Tags` / `TransitiveTagKeys` on the AssumeRole family | none; for a session, `aws:PrincipalTag/*` resolves to the assumed role's own tags |

Not implemented at all: managed policies, groups, permissions boundaries, service-linked roles, login profiles and MFA devices (so `aws:MultiFactorAuthPresent` and `aws:MultiFactorAuthAge` are never populated), and policy simulation — the full list is in [IAM API Reference](./IAM-API).

An unimplemented IAM action returns `InvalidAction`; an unimplemented STS action usually fails one step earlier, at signature verification, with `SignatureDoesNotMatch` / _"Credential should be scoped to correct service: 'iam'."_ — see [IAM API Reference](./IAM-API).

## ACLs

* ACLs in **versitygw** are more granular.  Separate ACLs can be created for users with different ids, rather than separate AWS accounts.
* **versitygw** supports only bucket-level ACLs: object ACLs are not supported.
* When setting ACLs, it is unnecessary to simultaneously set ACLs for the owner as well as other users to avoid cutting off owner access, since owner access is given by default.
* Bucket-level ACLs follow the direct-to-S3 structure below with a few differences:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlPolicy>
   <Owner>
      <DisplayName>string</DisplayName>
      <ID>string</ID>
   </Owner>
   <AccessControlList>
      <Grant>
         <Grantee>
            <DisplayName>string</DisplayName>
            <EmailAddress>string</EmailAddress>
            <ID>string</ID>
            <xsi:type>string</xsi:type>
            <URI>string</URI>
         </Grantee>
         <Permission>string</Permission>
      </Grant>
   </AccessControlList>
</AccessControlPolicy>

```

1. `DisplayName`, `EmailAddress`, `xsi:type` and `URI` properties are not used in **Grantee**.
2. The `DisplayName` property in **Owner** is omitted.
3. The `ID` property in **Owner** and **Grantee** is the user access key ID.

### Canned ACL translation

Only the following bucket canned ACLs are supported in the gateway: `private`, `public-read`, and `public-read-write`. These ACLs adhere to the translation rules specified below, where `all-users` indicates that the rules apply to all users.

**private**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlList>
   <Grant>
      <Grantee>
         <ID><bucket_owner_access_key_id></ID>
      </Grantee>
      <Permission>FULL_CONTROL</Permission>
   </Grant>
</AccessControlList>
```

**public-read**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlList>
   <Grant>
      <Grantee>
         <ID>all-users</ID>
      </Grantee>
      <Permission>READ</Permission>
   </Grant>
</AccessControlList>
```

**public-read-write**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlList>
   <Grant>
      <Grantee>
         <ID>all-users</ID>
      </Grantee>
      <Permission>READ</Permission>
   </Grant>
   <Grant>
      <Grantee>
         <ID>all-users</ID>
      </Grantee>
      <Permission>WRITE</Permission>
   </Grant>
</AccessControlList>
```

### AWS CLI usage

The `put-bucket-acl` action from **aws s3api** works slightly differently in the gateway. The `--grant-full-control`, `--grant-read`, `--grant-read-acp`, `--grant-write` and `--grant-write-acp` flags expect comma-separated user access key IDs. For example:
```
aws --endpoint-url <gateway_endpoint_url> s3api put-bucket-acl --bucket <bucket_name> --grant-read <"user1_key, user2_key..."> --grant-write <"user1_key, user2_key...">
```

* In the case of the `--access-control-policy` flag, the only required field is the **Grantee ID**.

### Comparison to AWS S3

| ACL     | Direct to S3 | versitygw |
|:------:   | :------------: | :----------:|
| READ | Allows grantee to list the objects in the bucket | Grants a user access to all read/get/list operations in the bucket (e.g. ListObjects(V2), GetObject, HeadBucket ...) |
| WRITE | Allows grantee to create new objects in the bucket. For the bucket and object owners of existing objects, also allows deletions and overwrites of those objects.  If the bucket ownership controls are set to BucketOwnerPreferred (without the PutObject x-amz-acl set to bucket-owner-full-control) or ObjectWriter, and no read-blocking policies are set, then uploader owns object and can also read it. | Grants a user access to all write operations in the bucket (e.g. PutObject, DeleteObject, initiate/abort multipart upload ...) |
| READ_ACP | Allows grantee to read the bucket ACL | Same |
| WRITE_ACP | Allows grantee to write the ACL for the applicable bucket | Same |
| FULL_CONTROL | Allows grantee the READ, WRITE, READ_ACP, and WRITE_ACP permissions on the bucket | Same |

## Bucket Locations

In S3, individual buckets can have locations different from the default, depending on what location the user specifies when creating the bucket.  In versitygw, buckets all automatically possess the location specified with the `--region` parameter on **versitygw** startup.  The default is `us-east-1`.  Any startup with a different `--region` specified automatically changes the returned **versitygw** bucket locations to that region.

## See Also

* [Standalone IAM Service](./Standalone-IAM)
* [IAM API Reference](./IAM-API)
* [Incompatibilities with AWS S3](./Incompatibilities-With-AWS-S3)
