The versitygw project has both client based integration tests (primarily for testing backends) and unit tests (primarily for testing the api handlers).

# Client
The versitygw command has a built in client test suite. This can be invoked against any running S3 service to check for S3 compatibility. This is useful when developing new backends to verify implementation. Run the gateway with whatever backend desired for testing.

For example, running with posix:
```
ROOT_ACCESS_KEY=myaccess ROOT_SECRET_KEY=mysecret ./versitygw posix /tmp/gw
```
Substitute posix and args for desired backend to test.

Then run the client side test suite:
```
./versitygw test -a myaccess -s mysecret -e http://127.0.0.1:7070 full-flow
```
The full-flow option will run through all of the tests in the [integration tests].(https://github.com/versity/versitygw/blob/main/integration/tests.go)

There is also a performance benchmark test to test upload and download speeds with various parameters. This can be invoked with the `bench` option.
```
% ./versitygw test bench -h       
NAME:
   versitygw test bench - Runs download/upload performance test on the gateway

USAGE:
   versitygw test bench [command options]

DESCRIPTION:
   Uploads/downloads some number(specified by flags) of files with some capacity(bytes).
         Logs the results to the console

OPTIONS:
   --files value        Number of objects to read/write (default: 1)
   --objsize value      Uploading object size (default: 0)
   --prefix value       Object name prefix
   --upload             Upload data to the gateway (default: false)
   --download           Download data to the gateway (default: false)
   --bucket value       Destination bucket name to read/write data
   --partSize value     Upload/download size per thread (default: 67108864)
   --concurrency value  Upload/download threads per object (default: 1)
   --checksumDis        Disable server checksum (default: false)
   --help, -h           show help
```

# IAM

The IAM test groups need more than one endpoint, so the repository ships two runner scripts in the top level directory that bring up the processes, run the right groups against them, and clean up afterwards.

Both scripts run `./versitygw` from the repository root, so build the binary first. `runiamtests.sh` additionally sets `GOCOVERDIR`, which only produces coverage data from a `make testbin` binary — that target is `go build -cover -race`, and a binary from a plain `make` runs the tests but leaves the coverage directories empty.

## runiamtests.sh

Exercises the standalone IAM API — the `iam` test group — against all three of its transports and storage backends in sequence. This is what the `functional-iam.yml` workflow runs.

```
make testbin
VAULT_ADDR=http://127.0.0.1:8200 VAULT_TOKEN=<provisioning-token> ./runiamtests.sh
```

The script needs `curl`, `jq` and `openssl` on `PATH` and refuses to start without them. It then runs three phases:

| Phase | Port | Storage | Coverage dir |
|---|---|---|---|
| HTTP | `:7075` | `--dir /tmp/iam` | `/tmp/iam.covdata` |
| HTTPS | `:7076` | `--dir /tmp/iam-https`, throwaway one-day self-signed certificate, group re-run with `--allow-insecure` | `/tmp/iam.https.covdata` |
| Vault | `:7077` | KV v2 mount `kv`, AppRole `iam-api-tests`, `--vault-secret-storage-path iam`, secret ID passed through `VGW_IAM_VAULT_ROLE_SECRET` | `/tmp/iam.vault.covdata` |

`/tmp/iam` and `/tmp/iam-https` are removed and recreated on every run, so each phase starts from an empty account store. Read a phase's coverage with `go tool covdata percent -i=<dir>`.

Two things about the Vault phase:

- `VAULT_ADDR` defaults to `http://127.0.0.1:8200`. `VAULT_TOKEN` has no default, and the abort `VAULT_TOKEN must contain a Vault provisioning token` fires only once phase 3 is reached — the HTTP and HTTPS phases run first, so the run looks healthy until it isn't.
- That token provisions the mount and the AppRole only. The IAM service under test authenticates with the AppRole, never with the provisioning token.

## runoidctests.sh

Runs the one group that needs a real, signed OIDC ID token: `s3-iam-session`, which collects every such test whatever endpoint it exercises, the IAM/STS-plane ones included. Every other web-identity test in the suite uses a fabricated token that never reaches real signature verification. The identity provider is GitHub Actions' own OIDC issuer, the one publicly reachable IdP available from inside CI, and minting a token from it requires a job holding `id-token: write` — which is why this script lives behind the `functional-iam-oidc.yml` workflow rather than the general functional suite.

```
make testbin
./runoidctests.sh
```

The script stands up the two-process topology itself: a standalone IAM service on `:7078` over `--dir /tmp/iam-oidc` with a private mTLS endpoint on `127.0.0.1:7079`, and a posix gateway on `:7077` over `/tmp/s3iam-oidc-gw` wired to that private endpoint with `--iam-standalone-endpoint` and the matching client-certificate and server-CA flags. Certificates come from `./genmtlscerts.sh /tmp/s3iam-oidc-certs 127.0.0.1`; see [Standalone IAM Setup](./Standalone-IAM-Setup) for the flag list and what that material contains. The tests then run as:

```
./versitygw test -a user -s pass -e http://127.0.0.1:7077 --iam-endpoint http://127.0.0.1:7078 s3-iam-session
```

Outside a GitHub Actions job, `ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` are simply not present, and every affected test skips itself with:

```
ACTIONS_ID_TOKEN_REQUEST_URL/ACTIONS_ID_TOKEN_REQUEST_TOKEN not set (expected outside a GitHub Actions job with id-token: write permission)
```

Running the script locally is therefore harmless but proves little: the processes come up and the group reports skips rather than passes.

## The gateway plus IAM stage in runtests.sh

The `s3-iam` group is run by neither script above — it is the last stage of `./runtests.sh`, which the `functional` workflow executes. That stage is the only one that runs two `versitygw` processes at once: an IAM service on `:7080` with a private mTLS endpoint on `127.0.0.1:7081` using the same `genmtlscerts.sh` material, and a posix gateway on `:7082` pointed at it. `runtests.sh` and the Windows runner `runtests.ps1` also run the `gw-iam` group against the plain HTTP and HTTPS gateways they start earlier.

## Running a group by hand

Any group can be run against services you started yourself. For the standalone IAM API:

```
./versitygw --health /healthz -p :7070 -a user -s pass iam --dir /tmp/iamtest
./versitygw test -a user -s pass -e http://127.0.0.1:7070 iam
```

See [Testing](./Testing) for the full list of groups and what each one covers.

# Unit
Invoke unit tests with the following:
```
go test ./...
```

If the [backend.Backend](https://github.com/versity/versitygw/blob/main/backend/backend.go#L28) interface definition changes, then the moq test definitions need to be re-generated:

Install moq if not done already:
```
go install github.com/matryer/moq@latest
```
Regenerate moq test definitions:
```
cd backend
go generate
```
This will regenerate this file:
```
/s3api/controllers/backend_moq_test.go
```
The tests in /s3api may need to be updated for any interface changes.

If the [auth.IAMService](https://github.com/versity/versitygw/blob/main/auth/iam.go#L31) interface definition changes, then the moq test definitions need to be re-generated:
```
cd auth
go generate
```
This will regenerate this file:
```
/s3api/controllers/iam_moq_test.go
```
The tests in /s3api may need to be updated for any interface changes.

# REST

As with **s3**, **versitygw** can be communicated with with the same REST API commands.  Below is an example of a script for the list-buckets command, probably the easiest command to send in REST format:

```
#!/usr/bin/env bash

# sample script for s3 list-buckets REST command

# Fields

payload=""
host="localhost:7070"
aws_region="<AWS region>"
aws_access_key_id="<key ID>"
aws_secret_access_key="<access key>"

# Step 1:  generate payload hash

payload_hash="$(echo -n "$1" | sha256sum | awk '{print $1}')"

# Step 2:  generate canonical hash

current_date_time=$(date -u +"%Y%m%dT%H%M%SZ")

canonical_request="GET
/

host:$host
x-amz-content-sha256:$payload_hash
x-amz-date:$current_date_time

host;x-amz-content-sha256;x-amz-date
$payload_hash"

canonical_request_hash="$(echo -n "$canonical_request" | openssl dgst -sha256 | awk '{print $2}')"

# Step 3:  create STS data string

year_month_day="$(echo "$current_date_time" | cut -c1-8)"

sts_data="AWS4-HMAC-SHA256
$current_date_time
$year_month_day/$aws_region/s3/aws4_request
$canonical_request_hash"

# Step 4:  generate signature

date_key=$(echo -n "$year_month_day" | openssl dgst -sha256 -mac HMAC -macopt key:"AWS4${aws_secret_access_key}" | awk '{print $2}')
date_region_key=$(echo -n "$aws_region" | openssl dgst -sha256 -mac HMAC -macopt hexkey:"$date_key" | awk '{print $2}')
date_region_service_key=$(echo -n "s3" | openssl dgst -sha256 -mac HMAC -macopt hexkey:"$date_region_key" | awk '{print $2}')
signing_key=$(echo -n "aws4_request" | openssl dgst -sha256 -mac HMAC -macopt hexkey:"$date_region_service_key" | awk '{print $2}')
signature=$(echo -n "$sts_data" | openssl dgst -sha256 \
                 -mac HMAC \
                 -macopt hexkey:"$signing_key" | awk '{print $2}')

# Step 5:  send curl command

curl -ks https://$host/ \
       -H "Authorization: AWS4-HMAC-SHA256 Credential=$aws_access_key_id/$year_month_day/$aws_region/s3/aws4_request,SignedHeaders=host;x-amz-content-sha256;x-amz-date,Signature=$signature" \
       -H "x-amz-content-sha256: $payload_hash" \
       -H "x-amz-date: $current_date_time"
```

**NOTES**:
* If sending a REST command with a payload, it needs to be added, and can be added to the **payload** parameter.  And as with the canonical request and STS strings, ensure that no extra space or unnecessary newlines are in the payload.
* If sending a message direct to S3 for comparison purposes, change the **host** parameter to `s3.amazonaws.com`, or `<bucket>.s3.amazonaws.com` if sending a REST command to a specific bucket
* Add the region, AWS user ID, and secret key
* The canonical request string varies by command.  To find the info/params for the command, S3 has documentation, e.g. https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListBuckets.html.  And info on how to convert to a canonical request string:  https://docs.aws.amazon.com/AmazonS3/latest/userguide/RESTAuthentication.html.
* If using `http` rather than `https`, change the protocol in the curl command.
* If there's a mistake, and sending directly to S3, S3 will return the expected correct signatures for the payload and the canonical request.  These can be used to debug.

# Running Tests Against Any S3 Endpoint
The test suite has a convenient docker container with all of the client utilities installed. To run the container, docker and docker-compose must be installed. See [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/) for instructions on how to install and run docker compose on various systems.

To run the tests, first clone the versitygw repo:
```
git clone https://github.com/versity/versitygw.git
cd versitygw
```

The tests need two buckets within the target endpoint. This is due to some tests validating copying objects between buckets. There are three config files to generate in the top level repo directory.

Create the configuration file `.env.direct` with the contents below. Replace <endpoint> with appropriate IP:PORT or hostname for the target endpoint. Many times, test buckets will be pre-created for running tests. If this is the case then setting `RECREATE_BUCKETS=false` will tell the test environment that the buckets already exist, and should not be removed and recreated within the tests. The `SKIP_BUCKET_OWNERSHIP_CONTROLS=true` can be set if the endpoint does not support the get/set bucket ownership controls. The `SKIP_POLICY=true` setting is needed for now since the tests run custom user management commands that are currently only supported within versitygw. We will be working to make this more generic in the future.

Example `.env.direct`:
```
AWS_PROFILE=versity
AWS_ENDPOINT_URL=http://<endpoint>
AWS_REGION=us-east-1
VERSITY_EXE=./versitygw
RUN_VERSITYGW=false
BUCKET_ONE_NAME=<bucket1>
BUCKET_TWO_NAME=<bucket2>
RECREATE_BUCKETS=false
S3CMD_CONFIG=./tests/s3cfg.local.direct
SECRETS_FILE=./tests/.secrets.direct
MC_ALIAS=versity
LOG_LEVEL=2
DIRECT=true
TEST_FILE_FOLDER=./versity-gwtest-files
REMOVE_TEST_FILE_FOLDER=false
SKIP_BUCKET_OWNERSHIP_CONTROLS=true
SKIP_POLICY=true
```

and the s3cmd config `s3cfg.local.direct`

```
# Setup endpoint
host_base = <endpoint>
host_bucket = <endpoint>
bucket_location = us-east-1
use_https = False
signurl_use_https = False

# Enable S3 v4 signature APIs
signature_v2 = False
```

and finally the secrets file `.secrets.direct`

```
AWS_ACCESS_KEY_ID=<access_key>
AWS_SECRET_ACCESS_KEY=<secret_key>
AWS_REGION=us-east-1
AWS_PROFILE=versity
```

To run tests, run the following in the top level repo directory:
```
docker-compose -f tests/docker-compose-bats.yml --project-directory . up direct
```

or

For arm64 platforms:

```
docker-compose -f tests/docker-compose-bats.yml build direct
docker-compose -f tests/docker-compose-bats.yml --project-directory . up direct
```

For x86_64 platforms:

```
docker-compose -f tests/docker-compose-bats.yml build --build-arg="AWS_CLI=awscli-exe-linux-x86_64.zip" --build-arg="MC_FOLDER=linux-amd64" direct
docker-compose -f tests/docker-compose-bats.yml up direct
```

# See Also

- [Testing](./Testing)
- [Integration Tests](./Integration-Tests)
- [Standalone IAM Setup](./Standalone-IAM-Setup)
