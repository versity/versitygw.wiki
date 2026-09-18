VersityGW accepts bug fixes, tests, documentation, and new functionality
through GitHub pull requests. Discuss substantial behavior or API changes in
an [issue](https://github.com/versity/versitygw/issues) before implementation
so the intended compatibility and design are clear.

## Repository layout

| Path | Purpose |
|---|---|
| `cmd/versitygw/` | Main gateway binary and built-in integration-test CLI |
| `cmd/vgwrdma/` | RDMA-enabled gateway binary |
| `cmd/internal/gwcli/` | Shared CLI subcommands used by the binaries |
| `embedgw/` | Public package for embedding the gateway in another Go program |
| `backend/` | Storage interface, shared helpers, and built-in backends |
| `plugins/` | Go plugin interface and example backend plugins |
| `s3api/` | S3 routing, middleware, controllers, and response handling |
| `iamapi/` | Standalone IAM/STS service, policy engine, and storage adapters |
| `auth/` | Gateway authentication, ACLs, bucket policies, and IAM clients |
| `s3response/`, `s3err/` | S3-compatible request/response types and errors |
| `website/`, `webui/` | Static website and WebGUI servers |
| `metrics/`, `s3log/`, `s3event/` | Telemetry, access logging, and notifications |
| `tests/integration/` | Go client integration and regression suites |
| `tests/` | BATS system tests, REST scripts, fixtures, and Docker environments |
| `.github/workflows/` | The authoritative CI jobs and platform matrices |

## Development workflow

1. Fork and clone the repository.
2. Create a focused branch from `main`.
3. Add or update tests with the implementation.
4. Run the smallest relevant checks locally, then broader checks before
   submitting.
5. Open a pull request linked to the issue and describe observable behavior,
   compatibility impact, and validation performed.

The module's Go version is declared in `go.mod`; use that version or newer.
Build the normal gateway with:

```shell
make
```

The RDMA binary has native CUDA/RDMA dependencies and a separate `make
vgwrdma` target. Most changes outside the RDMA packages do not require that
target locally.

## Required source headers

New source files should use the project's Apache-2.0 header and the current
year:

```go
// Copyright 2026 Versity Software
// This file is licensed under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
```

Contributions must be license-compatible and authored or legally contributed
by the submitter. Discuss third-party code with the maintainers before adding
it. It is fine to add your copyright headers along with the above.

## Local checks

Format changed Go files and run focused tests while developing:

```shell
gofmt -w path/to/changed.go
go test ./path/to/package
```

Before opening a pull request, run:

```shell
go test ./...
go vet ./...
```

Useful repository targets and suites include:

```shell
make check
make testbin
./runtests.sh
make test-host-style
make test-website-hosting
```

`make check` requires locally installed `staticcheck` and `golint`; CI runs
its own formatting, static analysis, vulnerability, build, and test jobs.
Use the targeted commands described in [Testing](./Testing) and
[Running Tests](./Running-Test-Suite) rather than running every environment
for a small change.

When `backend.Backend` or `auth.IAMService` changes, regenerate the checked-in
controller mocks:

```shell
go install github.com/matryer/moq@latest
go generate ./backend ./auth
```

Review the generated changes in
`s3api/controllers/backend_moq_test.go` and
`s3api/controllers/iam_moq_test.go`.

## Pull request expectations

- Keep changes focused and avoid unrelated cleanup.
- Preserve S3-compatible status codes, headers, and error bodies.
- Add unit tests for internal behavior and an integration regression test for
  externally observable behavior.
- Update CLI help and wiki documentation when adding flags or changing user
  behavior.
- Never commit credentials, generated local certificates, test data, or
  `.env`/`.secrets` files.
- Note platform or backend-specific behavior explicitly.

Pull requests run Go formatting and race-enabled unit tests, cross-platform
builds, plugin builds, staticcheck, CodeQL, govulncheck, functional Go
integration suites, BATS system suites, and specialized workflows such as
host-style, website, Azurite, sidecar, and IAM/OIDC testing.

## Related documentation

- [Project Testing](./Testing)
- [Running Tests](./Running-Test-Suite)
- [Integration Test Suites](./Integration-Tests)
- [Adding a Backend](./Adding-A-New-Backend)
- [Writing a Plugin Backend](./Plugin-Developer)
- [Embedding VersityGW](./Embedding-VersityGW)
