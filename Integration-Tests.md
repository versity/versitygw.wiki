The built-in integration client is implemented in `tests/integration/` and
compiled into `versitygw test`. It uses the AWS SDK for Go to drive a running
gateway or compatible endpoint and compares returned status, headers, data,
and errors with the expected S3 behavior.

Unlike Go unit tests, these tests require one or more live service processes.
They are regression tests for externally observable behavior and are the
preferred place to cover a fixed S3 compatibility bug.

## Running a group

Start a gateway:

```shell
ROOT_ACCESS_KEY=test-access ROOT_SECRET_KEY=test-secret \
  ./versitygw --iam-dir /tmp/vgw-iam posix /tmp/vgw-data
```

Run the general suite:

```shell
./versitygw test \
  --access test-access \
  --secret test-secret \
  --endpoint http://127.0.0.1:7070 \
  full-flow --parallel
```

Run a focused group or individual registered test:

```shell
./versitygw test -a test-access -s test-secret \
  -e http://127.0.0.1:7070 access-control

./versitygw test -a test-access -s test-secret \
  -e http://127.0.0.1:7070 PutObject_success
```

Use `./versitygw test --help` for the live command list. The registrations in
`cmd/versitygw/test.go` and `tests/integration/group-tests.go` are
authoritative.

## Suite map

| Group | Service topology | Main coverage |
|---|---|---|
| `full-flow` | One S3 gateway | Authentication, bucket/object APIs, multipart, policies, ACLs, CORS, website configuration APIs, Object Lock, POST Object, streaming payloads, public access, and built-in IAM |
| `website-hosting` | S3 API plus dedicated website listener | Host mapping, public reads, index/error documents, redirects, methods, and CORS |
| `posix` | POSIX backend | Filesystem namespace conflicts, directory objects, races, and disabled-versioning behavior |
| `scoutfs` | ScoutFS backend | Supported general flow and ScoutFS multipart/storage behavior |
| `gw-iam` | S3 gateway with a built-in IAM backend | `user`, `userplus`, and `admin` roles, bucket ownership, and user listings |
| `access-control` | One S3 gateway | Bucket ACLs and policies, condition operators and keys, public access, and conditional-write policies |
| `iam` | Standalone IAM public API | IAM/STS authentication, users, keys, roles, policies, OIDC providers, tags, and policy evaluation |
| `s3-iam` | S3 gateway plus standalone IAM private/public endpoints | Identity and bucket policy interaction, per-object batch authorization, conditions, principals, and governance bypass |
| `s3-iam-session` | Same topology plus an external OIDC issuer | Assumed-role sessions, session policy, temporary credentials, presigning, deleted roles, and identity keys |
| `noacl` | S3 gateway with ACLs disabled | Rejection and fallback behavior for ACL operations |
| `data-integrity-etag` | POSIX backend with the feature enabled | Single and multipart checksum-derived ETags |

`bench` and `throughput` are load-generation utilities, not correctness
suites.

## Full-flow modes

The `full-flow` command supports:

- `--parallel` to execute independent cases concurrently.
- `--versioning-enabled` for a gateway started with a versioning directory.
- `--azure-test-mode` for known Azurite/Azure capability differences.
- `--windows-test-mode` for platform-specific skips.
- `--sidecar-test-mode` for POSIX sidecar metadata restrictions.

Skips should identify a real backend or platform capability boundary. Do not
hide a regression by adding an unconditional skip.

## Multi-process IAM suites

The repository runners own the required topology:

- `runiamtests.sh` runs `iam` against standalone IAM with directory storage
  over HTTP and HTTPS, then Vault storage.
- The final stage of `runtests.sh` starts a standalone IAM private mTLS
  endpoint and an S3 gateway, then runs `s3-iam`.
- `runoidctests.sh` starts the same two-process shape and runs
  `s3-iam-session` using GitHub Actions as a live OIDC issuer.

The live OIDC cases skip outside a GitHub Actions job with
`id-token: write`; a local skipped run does not validate token signature
verification.

## Adding a regression test

1. Put the case in the file named for the operation or feature under
   `tests/integration/`.
2. Use the existing `actionHandler` helpers for setup and teardown.
3. Register it in the appropriate group in `group-tests.go`.
4. If useful for isolated debugging, add it to `GetIntTests` so its function
   name is available as a command.
5. Test expected S3 errors with the `s3err` helpers rather than matching only
   strings.
6. Add a dedicated group or workflow only when the test needs a distinct
   process topology or external dependency.

Keep test names descriptive and deterministic. Clean up resources through
the suite helpers, honor context timeouts, and avoid fixed sleeps when a
readiness check is possible.

## Relationship to system tests

The Go integration client and BATS system tests are complementary:

- Add a Go integration test for gateway behavior and precise API assertions.
- Add or update a BATS test when compatibility with AWS CLI, s3cmd, mc, or a
  raw signed REST request matters.

The old operation/client matrix was removed from this page because it became
stale as APIs and suites evolved. The registered Go groups and the tagged
BATS tests are the current source of truth.

## Related documentation

- [Project Testing](./Testing)
- [Running Tests](./Running-Test-Suite)
- [Contributing Changes](./Contributing-Changes)
- [Static Website Hosting](./Static-Website-Hosting)
