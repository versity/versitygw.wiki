# Running Tests

This page collects the repository commands used for local validation. For
test architecture and suite scope, see [Project Testing](./Testing) and
[Integration Test Suites](./Integration-Tests).

## Build and unit tests

```shell
make
go test ./...
```

Run one package or test while iterating:

```shell
go test ./backend/posix
go test ./auth -run TestBucketPolicy
go test ./website -run TestWebsiteHandler
```

CI's main Go test command is stricter:

```shell
make rdma/librcserver.a
go test -coverprofile profile.txt -race -v -timeout 30s -tags=github ./...
```

The RDMA archive is needed by that all-package CI build. Targeted non-RDMA
tests generally do not need the CUDA/RDMA toolchain.

Run formatting and static analysis with:

```shell
gofmt -w path/to/changed.go
make check
```

`make check` expects `staticcheck` and `golint` on `PATH`. CI separately runs
gofmt, staticcheck, CodeQL, and `govulncheck`.

## Built-in integration client

Build and start a gateway:

```shell
make
mkdir -p /tmp/vgw-data /tmp/vgw-iam

ROOT_ACCESS_KEY=test-access ROOT_SECRET_KEY=test-secret \
  ./versitygw --iam-dir /tmp/vgw-iam posix /tmp/vgw-data
```

In another terminal:

```shell
./versitygw test \
  --access test-access \
  --secret test-secret \
  --endpoint http://127.0.0.1:7070 \
  full-flow --parallel
```

Replace `full-flow` with a focused group or registered test name. Common
groups include `posix`, `scoutfs`, `access-control`, `gw-iam`, `noacl`, and
`data-integrity-etag`.

Website hosting needs both endpoints:

```shell
./versitygw \
  --port :7070 \
  --website :8080 \
  --website-domain example.test \
  --access test-access \
  --secret test-secret \
  posix /tmp/vgw-data

./versitygw test \
  -a test-access -s test-secret \
  -e http://127.0.0.1:7070 \
  website-hosting \
  --scheme http \
  --domain example.test \
  --port 8080
```

The repository's containerized version configures host resolution:

```shell
make test-website-hosting
```

Host-style S3 routing has a separate Compose suite:

```shell
make test-host-style
```

## Functional runner

Build an instrumented, race-enabled binary and run the main POSIX matrix:

```shell
make testbin
./runtests.sh
```

`runtests.sh` covers HTTP and HTTPS, versioning enabled and disabled, POSIX
specific cases, built-in IAM, ACL-disabled mode, data-integrity ETags, and the
S3-plus-standalone-IAM topology. Use:

```shell
./runtests.sh --sidecar
./runtests.sh --skip-data-integrity-etag-tests
```

`make testbin` is required for meaningful `GOCOVERDIR` output because it
builds the executable with `-cover -race`.

## Standalone IAM runners

Run the IAM API suite over HTTP, HTTPS, and Vault:

```shell
make testbin
VAULT_ADDR=http://127.0.0.1:8200 \
VAULT_TOKEN=<provisioning-token> \
./runiamtests.sh
```

The script requires `curl`, `jq`, and `openssl`. It provisions a temporary
Vault KV v2 mount and AppRole; the root token is used for test provisioning,
not by the IAM service itself.

Run the live OIDC/session suite:

```shell
make testbin
./runoidctests.sh
```

This suite requires GitHub Actions OIDC environment variables. Outside a job
with `id-token: write`, the live-token tests skip and the run does not prove
OIDC signature validation.

## BATS system tests

The BATS suite is under `tests/`. Install its client dependencies and create
an environment file as described in
[`tests/README.md`](https://github.com/versity/versitygw/tree/main/tests#readme).

List and run suites:

```shell
tests/run.sh -l
VERSITYGW_TEST_ENV=tests/.env tests/run.sh <suite>
```

Run one BATS test:

```shell
VERSITYGW_TEST_ENV=tests/.env \
  bats tests/test_rest_bucket.sh \
  --filter "REST - HeadBucket"
```

Containerized configurations live in `tests/docker-compose-bats.yml`. Use
the exact service and environment appropriate to POSIX, S3 proxy, or direct
endpoint testing; never commit `.env` or `.secrets` files.

## Coverage

For package tests:

```shell
go test -coverprofile profile.txt ./...
go tool cover -html=profile.txt
```

For an instrumented gateway process:

```shell
GOCOVERDIR=/tmp/covdata ./versitygw [options] posix /tmp/vgw-data
go tool covdata percent -i=/tmp/covdata
```

The runner scripts create separate coverage directories for their
topologies. Their comments and CI workflow are the authoritative directory
list.

## Generated mocks

After changing `backend.Backend` or `auth.IAMService`:

```shell
go install github.com/matryer/moq@latest
go generate ./backend ./auth
```

Then rerun the affected controller and package tests.

## Related documentation

- [Project Testing](./Testing)
- [Integration Test Suites](./Integration-Tests)
- [Contributing Changes](./Contributing-Changes)
- [Debugging and Profiling](./Debugging)
