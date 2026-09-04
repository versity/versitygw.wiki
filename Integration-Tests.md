VersityGW has a comprehensive integration test suite for validating various clients against the S3 service. These tests are automatically run with GitHub Actions on all pull requests before merging and main when updated. This helps to ensure compatible functionality for tested clients with all code changes.

Not all tests are relevant for all backend storage system types. See the backend system specific page for details on supported operations for that backed system. The tables below are more reflective of the gateway frontend handler capabilities, and if the api service is being tested with any backend.

## Test environment

The tests are all written in bash using [bats](https://bats-core.readthedocs.io/en/stable/) test framework. This was selected to easily run the client commands as a user would. This also gives good test output so that these can be run in CI jobs.

## Running the tests

The tests can be run directly if all of the dependencies are available, or can can be run from a docker container. See [tests README](https://github.com/versity/versitygw/tree/main/tests) for more details on running test.

## Test Matrix

| symbol | meaning |
| :------: | ------- |
| ✅ | tested and passing |
| ❌ | tested and failing |
| ⚪ | not tested |
| ❗ | partially tested |
| ❎ | not applicable |
| ❓ | needs to be verified |

### supported operations
| API | aws-cli s3 | aws-cli s3api | s3cmd | mc | REST | Notes |
| :---: | :------: | :-------: | :-----: | :--: | :--: | :-----: |
| abort-multipart-upload | ❎ | ✅ | ❎ | ❎ | ✅ |
| complete-multipart-upload | ✅ | ✅ | ✅ | ✅ | ✅ | No way to manually trigger multipart upload in **aws-cli s3**, **s3cmd**, **mc**, will automatically do so if file is above certain size |
| copy-object | ✅ | ✅ | ✅ | ✅ | ✅ | Includes **aws cli**, **s3cmd**, and **mc** '**cp**' command |
| create-bucket | ✅ | ✅ | ✅ | ✅ | ✅ |
| create-multipart-upload | ❎ | ✅ | ❎ | ❎ | ✅ | **versitygw** has no multipart upload size minimum |
| delete-bucket | ✅ | ✅ | ✅ | ✅ | ✅ |
| delete-bucket-cors |  ⚪ |  ⚪ |  ⚪ | ⚪ | ✅ |
| delete-bucket-ownership-controls | ⚪ | ⚪ | ⚪ | ⚪ | ✅ | |
| delete-bucket-policy | ❎ | ✅ | ✅ | ✅ | ✅ |
| delete-bucket-tagging | ❎ |  ✅ |  ❎ |  ✅ | ✅ |
| delete-object | ✅ | ✅ | ✅ | ✅ | ✅ |
| delete-object-tagging | ❎ | ✅  |  ❎ |  ✅ | ✅ |
| delete-objects | ✅ | ✅ | ✅ | ✅ | ✅ | Refers to recursive deletion for **aws-cli s3**, **s3cmd**, and **mc** |
| get-bucket-acl | ❎ | ✅ | ❗ | ❎ | ✅ | Data successfully retrieved in **s3cmd**, but needs to be parsed and verified **NOTE:** awaiting changes for the underlying command before testing |
| get-bucket-cors |  ⚪ |  ⚪ |  ⚪ | ⚪ | ✅ |
| get-bucket-location | ❎ |  ✅ |  ✅ |  ✅ | ✅ |
| get-bucket-ownership-controls | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| get-bucket-policy | ❎ | ✅ | ✅ | ✅ | ✅ |
| get-bucket-policy-status |  ⚪ |  ⚪ |  ⚪ | ⚪ | ✅ |
| get-bucket-tagging | ❎ | ✅ | ❎ | ✅ | ✅ |
| get-bucket-versioning | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| get-object | ✅ | ✅ | ✅ | ✅ | ✅ |
| get-object-acl | ❎ |  ❎ |  ❎ | ❎ | ❎ | **As of May 13, 2024, not implemented** |
| get-object-attributes | ❎ |  ✅ | ❎ |  ❎ | ✅ |
| get-object-legal-hold | ❎ |  ✅ | ❎ | ❎ | ✅ |
| get-object-lock-configuration | ❎ |  ✅ | ❎ |  ❎ | ✅ |
| get-object-retention | ❎ |  ✅ |  ❎ |  ❎ | ✅ | Test only runs in debug mode, need to fix |
| get-object-tagging | ❎ | ✅ | ⚪ | ✅ | ✅ |
| head-bucket | ❎ | ✅ | ✅ | ✅ | ✅ |
| head-object | ❎ | ✅ | ✅ | ✅ | ✅ |
| list-buckets | ✅ | ✅ | ✅ | ✅ | ✅ |
| list-multipart-uploads | ❎ | ✅ | ❎ | ❎ | ✅ |
| list-object-versions | ❎ |  ❎ |  ❎ |  ❎ | ✅ |
| list-objects | ✅ | ✅ | ✅ | ✅ | ✅ | For REST, virtual bucket URLs are not supported
| list-objects-v2 | ❎ | ✅ | ❎ | ❎ | ✅ | Needs to be double-checked in REST, may be missing |
| list-parts | ❎ | ✅ | ❎ | ❎ | ✅ |
| put-bucket-acl | ❎ |  ✅ |  ❓ |  ❎ | ✅ | https://github.com/versity/versitygw/issues/561 **NOTE:** this command refers to changing the local bucket ACLs for versitygw users, not the remote ACLs on S3 **ANOTHER NOTE:** awaiting changes for the underlying command before testing |
| put-bucket-cors |  ⚪ |  ⚪ |  ⚪ | ⚪ | ✅ |
| put-bucket-ownership-controls | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| put-bucket-policy | ❎ | ✅ | ✅ | ✅ | ✅ |
| put-bucket-tagging | ❎ | ✅ | ❎ | ✅ | ✅ |
| put-bucket-versioning | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| put-object | ✅ | ✅ | ✅ | ✅ | ✅ |
| put-object-acl | ❎ |  ❎ |  ❎ |  ❎ | ❎ | **As of May 13, 2024, not implemented** |
| put-object-legal-hold | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| put-object-lock-configuration | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| put-object-retention | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| put-object-tagging | ❎ | ✅ | ❎ | ✅ | ✅ |
| restore-object | ❎ |  ❎ |  ❎ |  ❎ | ❎ |  **As of May 20, 2024, not implemented** |
| select-object-content | ❎ | ❎ | ❎ | ❎ | ❎ | **As of May 20, 2024, not implemented** (and discontinued in 2024 with the exception of users already using this command, see https://aws.amazon.com/blogs/storage/how-to-optimize-querying-your-data-in-amazon-s3/) |
| upload-part | ❎ |  ✅ |  ❎ |  ❎ | ✅ |
| upload-part-copy | ❎ |  ✅ |  ❎ |  ❎ | ✅ |

| commands | s3 | s3api | s3cmd | mc |
| :------: | :-: | :---: | :---: | :-: |
| generate presign URL |  ✅ | ❎ |  ❌ |  ✅ |

### User tests

This matrix covers the built-in IAM backends only — the `admin`/`userplus`/`user` role model that the gateway applies when accounts come from `--iam-dir`, LDAP, Vault, FreeIPA or the S3 IAM backend. The standalone IAM service has no such roles; its identities are covered by the suites below.

| User type | aws | s3cmd | mc |
|:---------:|:---:|:-----:|:--:|
| admin | ✅ | ✅ | ⚪ |
| userplus | ✅ | ✅ | ⚪ |
| user | ✅ | ✅ | ⚪ |

### IAM tests

Four Go suites cover the standalone IAM service. None is part of `full-flow`, since each needs a process topology of its own; see [Testing](./Testing) for what each test group covers and [Running Test Suite](./Running-Test-Suite) for the scripts that stand the processes up.

| Suite file | Test group | Scope |
|---|---|---|
| `iam_access_control.go` | `iam` | Identity-policy and role trust-policy evaluation against the IAM service's own API |
| `s3_iam_access_control.go`, `s3_iam_principals.go` | `s3-iam` | The S3 data plane under standalone IAM: identity and bucket policies, condition keys, credential state, access key last-used recording, and every accepted and rejected bucket-policy `Principal` form — see [Bucket Policies](./Bucket-Policies) |
| `s3_iam_session_access_control.go` | `s3-iam-session` | The same ground for assumed-role session credentials, session principals included |

The whole `s3-iam-session` group skips itself outside GitHub Actions (see [Running Test Suite](./Running-Test-Suite)); the tests that need a real token are `S3IAMSession_AssumeRoleWithWebIdentity_github_oidc_live`, the only one performing real RS256 signature verification against a live JWKS, and the two role last-used tests, `S3IAMSession_GetRole_role_last_used_recorded` (IAM/STS plane) and `S3IAMSession_role_last_used_records_s3` (S3 plane).

### s3 api ops not expected to be used by gateway
(open an issue to request functionality)

(NOTE:  a checkmark below means the command has been tested as not implemented)

| API | aws-cli s3api | s3cmd | mc | REST | Notes |
| :---: | :-------: | :-----: | :--: | :--: | :--: |
| delete-bucket-analytics-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-encryption |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-intelligent-tiering-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-inventory-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-lifecycle |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-metrics-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-replication |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-bucket-website |  ⚪ |  ⚪ |  ⚪ | ✅ |
| delete-public-access-block |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-accelerate-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-analytics-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-encryption |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-intelligent-tiering-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-inventory-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-lifecycle-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-logging |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-metrics-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-notification-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-replication |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-request-payment |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-bucket-website |  ⚪ |  ⚪ |  ⚪ | ✅ |
| get-object-torrent |  ⚪ |  ⚪ |  ⚪ | ❎ | No longer supported, but still in S3's documentation with no explanation |
| get-public-access-block |  ⚪ |  ⚪ |  ⚪ | ✅ |
| list-bucket-analytics-configurations |  ⚪ |  ⚪ |  ⚪ | ✅ |
| list-bucket-intelligent-tiering-configurations |  ⚪ |  ⚪ |  ⚪ | ✅ |
| list-bucket-inventory-configurations |  ⚪ |  ⚪ |  ⚪ | ✅ |
| list-bucket-metrics-configurations |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-accelerate-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-analytics-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-encryption |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-intelligent-tiering-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-inventory-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-lifecycle-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-logging |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-metrics-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-notification-configuration |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-replication |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-request-payment |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-bucket-website |  ⚪ |  ⚪ |  ⚪ | ✅ |
| put-public-access-block |  ⚪ |  ⚪ |  ⚪ | ✅ |
| write-get-object-response |  ⚪ |  ⚪ |  ⚪ | ❎ | Does not use normal S3 bucket and key endpoints |

## Test failure notes
The s3cmd generate presign URL does not appear to provide all required request headers, see [#478](https://github.com/versity/versitygw/issues/478).

## See Also

- [Testing](./Testing)
- [Running Test Suite](./Running-Test-Suite)
- [Standalone IAM](./Standalone-IAM)
