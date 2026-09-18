A backend translates the S3 operations accepted by the frontend into
operations on a storage system. In-tree backends are Go packages under
`backend/`; out-of-tree backends can use the [plugin interface](./Plugin-Developer).

## Implement the backend interface

Create a package such as `backend/mystorage`. The authoritative contract is
`backend.Backend` in
[`backend/backend.go`](https://github.com/versity/versitygw/blob/main/backend/backend.go).
It includes bucket, object, multipart, tagging, Object Lock, CORS, website,
versioning, and gateway-specific administration operations.

Embed `backend.BackendUnsupported` while developing a partial backend:

```go
package mystorage

import "github.com/versity/versitygw/backend"

type Backend struct {
	backend.BackendUnsupported
}

func (b *Backend) String() string {
	return "My Storage"
}

func (b *Backend) Shutdown() {
	// Close clients, workers, and other backend-owned resources.
}
```

Unimplemented methods then return `NotImplemented` rather than requiring
empty stubs. Override every operation the storage system supports. Also
implement `NormalizeObjectKey` when the backend transforms names; policy
resource matching must use the same normalized key as storage operations.

Constructors should validate configuration and storage capabilities before
returning. Return startup errors rather than deferring predictable failures
until the first request.

## Preserve API semantics

Backend methods are below the S3 router and authorization layers, but they
still own important compatibility behavior:

- Translate native errors into `s3err` errors with the correct S3 status and
  code.
- Honor request contexts and stop blocking work when they are canceled.
- Close response bodies, file descriptors, clients, and background workers.
- Return quoted ETags where the S3 response contract requires them.
- Preserve metadata, tags, checksums, conditional requests, ranges, and
  version IDs supported by the method.
- Avoid partial-success fallbacks that report success after storage failed.
- Make `Shutdown` idempotent enough for orderly process termination.

Use the existing POSIX, S3 proxy, and Azure implementations as patterns. The
POSIX backend provides the broadest feature coverage; a network-service
backend will usually resemble `backend/s3proxy` or `backend/azure`.

## Add the CLI subcommand

Shared backend commands live in `cmd/internal/gwcli`, not directly in
`cmd/versitygw`. Add `cmd/internal/gwcli/mystorage.go`:

```go
package gwcli

import (
	"fmt"

	"github.com/urfave/cli/v2"
	"github.com/versity/versitygw/backend/mystorage"
)

func MyStorageCommand() *cli.Command {
	return &cli.Command{
		Name:   "mystorage",
		Usage:  "my storage backend",
		Action: runMyStorage,
		Flags:  []cli.Flag{/* backend-specific flags */},
	}
}

func runMyStorage(ctx *cli.Context) error {
	be, err := mystorage.New(/* parsed options */)
	if err != nil {
		return fmt.Errorf("init mystorage: %w", err)
	}

	return RunGateway(ctx.Context, be)
}
```

Register `gwcli.MyStorageCommand()` in the command list in
`cmd/versitygw/main.go`. If the backend is also supported by `vgwrdma`,
register it in `cmd/vgwrdma/main.go` and add it to that binary's
`gatewayCommands` set.

`gwcli.RunGateway` is injected by the hosting binary. This keeps backend CLI
construction reusable while `embedgw` owns server assembly and lifecycle.
Do not create another independent HTTP server in the backend command.

## Add tests

Use several layers:

1. Add package unit tests beside the backend implementation.
2. Run the built-in Go client suite against a live instance:

   ```shell
   ./versitygw test \
     --access test-access \
     --secret test-secret \
     --endpoint http://127.0.0.1:7070 \
     full-flow
   ```

3. Add backend-specific cases to `tests/integration/` and expose a focused
   `versitygw test` group if they do not belong in `full-flow`.
4. Add a Docker Compose service and workflow when CI needs an external
   storage service, following the Azurite and website-hosting environments.
5. Run relevant BATS suites in `tests/` to verify AWS CLI, s3cmd, mc, and raw
   REST behavior.

Backend capability differences should be explicit skips controlled by a
backend test mode, not accepted failures. See [Testing](./Testing) and
[Integration Test Suites](./Integration-Tests).

If the interface changes, regenerate the controller mock:

```shell
go install github.com/matryer/moq@latest
go generate ./backend
```

An interface change also breaks binary compatibility with previously built
Go backend plugins. Avoid changing `backend.Backend` unless the new behavior
cannot be represented by the existing contract.

## Document and expose the backend

- Add a backend page with setup, credentials, supported operations, metadata
  mapping, consistency, limits, and failure behavior.
- Add the page under **User → Backends** in `_Sidebar.md`.
- Add the backend to user-facing support lists and build/package wiring.
- Keep flags and environment variables in CLI help and documentation aligned.

## Related documentation

- [Writing a Plugin Backend](./Plugin-Developer)
- [Embedding VersityGW](./Embedding-VersityGW)
- [Project Testing](./Testing)
- [Running Tests](./Running-Test-Suite)
