## Docker containers for releases

DockerHub - [versity/versitygw](https://hub.docker.com/r/versity/versitygw)
```
docker pull versity/versitygw
```

GitHub container registry - [versitygw](https://github.com/versity/versitygw/pkgs/container/versitygw)
```
docker pull ghcr.io/versity/versitygw:latest
```

## Running with Docker

The container image accepts the same CLI arguments as the native binary. Pass them directly after the image name:

```bash
docker run --rm versity/versitygw:latest --version
```

The container can also be configured entirely through environment variables (see the [docker-entrypoint.sh](https://github.com/versity/versitygw/blob/main/docker-entrypoint.sh) for details). Set `VGW_BACKEND` to select the backend and provide additional options via env vars corresponding to each CLI flag (e.g. `VGW_IAM_DIR`, `VGW_VERSIONING_DIR`, `VGW_PORT`).

For container-native audit logging, set `VGW_ACCESS_LOG=stdout` and
`VGW_ADMIN_ACCESS_LOG=stderr`; `-` is also accepted as an alias for stdout.
Set `VGW_QUIET=true` if the default request summary would duplicate the S3
audit stream. Let the container runtime rotate standard streams. File logging
requires a persistent volume and a `SIGHUP` after an external rotator renames
the active file. See [S3 and Admin Access Logging](./S3-server-access-log).

### Choosing a command with VGW_BACKEND

`VGW_BACKEND` selects which `versitygw` subcommand the entrypoint runs: `posix`, `scoutfs`, `s3`, `azure`, `plugin` or `iam`. The last one does not run an S3 gateway at all — it runs the [standalone IAM service](./Standalone-IAM), the `versitygw iam` process that serves the AWS-compatible IAM Query API. Any other value, or no value and no arguments, stops the container immediately:

```
VGW_BACKEND invalid backend (was 'foo').

No command arguments were provided and VGW_BACKEND is unset.
Set VGW_BACKEND to one of: posix, scoutfs, s3, azure, plugin, iam
or pass explicit arguments to the container to run the versitygw command directly.
```

### How the entrypoint assembles the command line

The entrypoint builds exactly one command, in this order:

```
versitygw $VGW_ARGS <VGW_BACKEND> $VGW_BACKEND_ARG $VGW_BACKEND_ARGS
```

| Variable | Position | Use it for |
|---|---|---|
| `VGW_ARGS` | before the subcommand | Global options: `--port`, `--access`, `--secret`, `--cert`, `--key`, `--health`, `--log-level`, `--cors-allow-origin`, `--quiet`, `--region` |
| `VGW_BACKEND` | the subcommand itself | `posix`, `scoutfs`, `s3`, `azure`, `plugin`, `iam` |
| `VGW_BACKEND_ARG` | after the subcommand | A single argument, passed through without word splitting (e.g. a POSIX root path containing spaces) |
| `VGW_BACKEND_ARGS` | after the subcommand | Subcommand options, split on whitespace |

Global options must precede the subcommand, so for `VGW_BACKEND=iam` every `--dir` / `--vault-*` / `--private-*` option goes in `VGW_BACKEND_ARG(S)`. Each also has its own environment variable (`VGW_IAM_DIR`, `VGW_IAM_PRIVATE_PORTS`, and so on — see [Standalone IAM setup](./Standalone-IAM-Setup)), which is usually simpler than assembling argument strings and is the route the Helm chart takes.

> [!WARNING]
> Passing explicit arguments to the container bypasses the environment path entirely. When `docker run … <image> <args>` supplies any arguments, the entrypoint `exec`s them as-is and never reads `VGW_BACKEND`, `VGW_ARGS`, `VGW_BACKEND_ARG` or `VGW_BACKEND_ARGS`. Per-option variables such as `VGW_IAM_DIR` are still read by the binary itself, so mixing the two styles silently drops only the argument-assembly half.

### Running the standalone IAM service with Docker

The standalone IAM service needs a root credential, a listen address for its public control-plane API, one storage backend, and — for any S3 gateway that reaches it over TCP — an mTLS-protected private endpoint. See [Standalone IAM setup](./Standalone-IAM-Setup) for the full option reference.

For a local trial, generate throwaway mTLS material with the repository's helper script (test-only certificates; see [TLS](./TLS) for real ones). The endpoint is verified with standard Go certificate verification and no hostname override, so an `<ip>:<port>` endpoint needs a certificate with a matching **IP SAN** — which is why the container's address is fixed here and passed to the script:

```bash
docker network create --subnet 172.28.0.0/16 vgw-net
./genmtlscerts.sh ./iam-certs 172.28.0.10
mkdir -p ./iam-data
```

Start the IAM service:

```bash
docker run -d --name versitygw-iam \
  --network vgw-net --ip 172.28.0.10 \
  -p 7070:7070 \
  -v ./iam-data:/data/iam \
  -v ./iam-certs:/certs:ro \
  -e ROOT_ACCESS_KEY=myaccesskey \
  -e ROOT_SECRET_KEY=mysecretkey \
  -e VGW_BACKEND=iam \
  -e VGW_ARGS="--port :7070 --health /_/health" \
  -e VGW_BACKEND_ARGS="--dir /data/iam --private-ports :7443 --private-cert /certs/iam-server.pem --private-cert-key /certs/iam-server.key --private-client-ca /certs/ca.pem" \
  ghcr.io/versity/versitygw:latest
```

Note that only the public API port is published to the host. The private endpoint stays on the container network, which is where it belongs — it is the gateway control channel, not a user-facing API.

Point an S3 gateway at it from the same network:

```bash
docker run -d --name versitygw \
  --network vgw-net \
  -p 8080:7070 \
  -v ./s3-data:/data/s3 \
  -v ./iam-certs:/certs:ro \
  -e ROOT_ACCESS_KEY=myaccesskey \
  -e ROOT_SECRET_KEY=mysecretkey \
  -e VGW_BACKEND=posix \
  -e VGW_BACKEND_ARGS=/data/s3 \
  -e VGW_IAM_STANDALONE_ENDPOINT=172.28.0.10:7443 \
  -e VGW_IAM_STANDALONE_CLIENT_CERT=/certs/gw-client.pem \
  -e VGW_IAM_STANDALONE_CLIENT_CERT_KEY=/certs/gw-client.key \
  -e VGW_IAM_STANDALONE_SERVER_CA=/certs/ca.pem \
  ghcr.io/versity/versitygw:latest
```

Create accounts against the public IAM API on port 7070 as shown in [Standalone IAM](./Standalone-IAM).

> [!IMPORTANT]
> The IAM and STS APIs only accept signatures scoped to region `us-east-1`, regardless of what the S3 gateway's `--region` is set to. Pass `--region us-east-1` (or set `AWS_REGION`) for every `aws iam` / `aws sts` call.

Two container-specific details:

- The IAM directory must already exist. The file store writes `iam.json` and `iam.json.backup` into it but never creates the directory itself, so bind-mount it (as above) or pre-create it in the image.
- The image carries no `USER` directive, so it runs as root unless you pass `--user`. The Helm chart overrides this with `runAsUser`/`runAsGroup` 1000 and `readOnlyRootFilesystem: true`.

## Docker Compose Quickstart (POSIX backend)

The example below mirrors the [Quickstart](./Quickstart) guide. It runs versitygw with a POSIX backend, hosting three local directories:

| Host path | Container path | Purpose |
|---|---|---|
| `./data/s3` | `/data/s3` | S3 object data (the gateway root) |
| `./data/versioning` | `/data/versioning` | Shadow namespace for object versioning |
| `./data/iam` | `/data/iam` | Flat-file IAM account storage |

| Port | Purpose |
|---|---|
| `7070` | S3 API |
| `7071` | Admin API (used by the WebUI) |
| `8080` | WebUI browser interface |

Create a `docker-compose.yml`:

```yaml
services:
  versitygw:
    image: ghcr.io/versity/versitygw:latest
    ports:
      - "7070:7070"
      - "7071:7071"
      - "8080:8080"
    environment:
      ROOT_ACCESS_KEY: myaccesskey
      ROOT_SECRET_KEY: mysecretkey
      VGW_PORT: ":7070"
      VGW_IAM_DIR: /data/iam
      VGW_VERSIONING_DIR: /data/versioning
      VGW_BACKEND: posix
      VGW_BACKEND_ARGS: /data/s3
      VGW_ADMIN_PORT: ":7071"
      VGW_WEBUI_PORT: ":8080"
      VGW_WEBUI_GATEWAYS: "http://localhost:7070"
      VGW_WEBUI_ADMIN_GATEWAYS: "http://localhost:7071"
    volumes:
      - ./data/s3:/data/s3
      - ./data/versioning:/data/versioning
      - ./data/iam:/data/iam
    restart: unless-stopped
```

Start the gateway:

```bash
mkdir -p ./data/s3 ./data/versioning ./data/iam
docker compose up -d
```

Once running, open the WebUI at **http://localhost:8080** to browse buckets and manage users. See [WebGUI](./WebGUI) for details.

Test with the AWS CLI:

```bash
export AWS_ACCESS_KEY_ID=myaccesskey
export AWS_SECRET_ACCESS_KEY=mysecretkey

# Create a bucket
aws --endpoint-url http://127.0.0.1:7070 s3 mb s3://mybucket

# Upload a file
aws --endpoint-url http://127.0.0.1:7070 s3 cp myfile.txt s3://mybucket/myfile.txt

# List objects
aws --endpoint-url http://127.0.0.1:7070 s3 ls s3://mybucket
```

> **Note:** `ROOT_ACCESS_KEY` / `ROOT_SECRET_KEY` set the single root credential. For multi-user access, enable `VGW_IAM_DIR` (shown above) and use the [Admin API](./Admin-APIs) or [WebGUI](./WebGUI) to create additional accounts. See [Multi-Tenant](./Multi-Tenant) for more details.

---

## Helm Chart

A Helm chart is provided for running versitygw on Kubernetes. The chart is published to the GitHub Container Registry as an OCI artifact:

**Chart registry:** [ghcr.io/versity/versitygw/charts/versitygw](https://github.com/versity/versitygw/pkgs/container/versitygw%2Fcharts%2Fversitygw)

### Prerequisites

- Kubernetes **1.19+**
- Helm **3.8+** (OCI registry support required)
- Optional: [cert-manager](https://cert-manager.io/) for automatic TLS certificate provisioning — required when any of `certificate.create`, `iam.standalone.certificate.create` or `iamServer.private.certificate.create` is enabled

### Basic installation

Install with a POSIX backend, PersistentVolumeClaim, and WebUI enabled:

```bash
helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
  --set auth.accessKey=myaccesskey \
  --set auth.secretKey=mysecretkey \
  --set gateway.backend.type=posix \
  --set persistence.enabled=true \
  --set admin.enabled=true \
  --set webui.enabled=true
```

To access the WebUI, port-forward the WebUI port and set the gateway endpoints:

```bash
kubectl port-forward svc/versitygw 7070:7070 7071:7071 8080:8080
```

Then open **http://localhost:8080** in your browser.

> **Note:** `webui.apiGateways` and `webui.adminGateways` tell the WebUI where to reach the S3 and Admin APIs. When using port-forwarding these default to `localhost`. When exposing the service externally (Ingress, LoadBalancer, etc.) set them to the publicly reachable hostnames — see the [TLS example](#tls-with-cert-manager) below.

> **Production note:** Passing credentials via `--set` stores them in Helm's release history in plain text. For production, create a Kubernetes Secret first and reference it:
> ```bash
> kubectl create secret generic versitygw-creds \
>   --from-literal=rootAccessKeyId=myaccesskey \
>   --from-literal=rootSecretAccessKey=mysecretkey
>
> helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
>   --set auth.existingSecret=versitygw-creds \
>   --set gateway.backend.type=posix \
>   --set persistence.enabled=true \
>   --set admin.enabled=true \
>   --set webui.enabled=true
> ```

### Multi-user deployment with IAM and Admin API

Enable the flat-file IAM service and the Admin API to manage users:

```yaml
# values.yaml
auth:
  existingSecret: versitygw-creds

gateway:
  backend:
    type: posix
    args: /mnt/data

iam:
  enabled: true        # stores accounts under /mnt/iam (sub-path of the PVC)

admin:
  enabled: true        # exposes the management API on port 7071
  port: 7071

webui:
  enabled: true        # browser-based management UI on port 8080
  port: 8080
  apiGateways:
    - http://s3.example.com   # externally reachable S3 API endpoint
  adminGateways:
    - http://s3-admin.example.com  # externally reachable Admin API endpoint

persistence:
  enabled: true
  size: 50Gi
```

```bash
helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
  -f values.yaml
```

Once running, use the [Admin API](./Admin-APIs) or the [WebGUI](./WebGUI) to create and manage user accounts.

That is `iam.type: internal` (the default): a flat-file IAM store inside each gateway pod, limited to a single gateway replica. For centralized identity that scales independently of the gateways, see [Standalone IAM service](#standalone-iam-service) below.

### Standalone IAM service

Setting `iam.type: standalone` moves identity out of the gateway pod entirely: the gateway keeps no accounts of its own and resolves every credential, policy decision and principal through a separate `versitygw iam` process over a private mTLS control channel. The chart can deploy that process for you (`iamServer.enabled: true`) or point the gateway at an externally managed one (`iam.standalone.endpoint`). Read [Standalone IAM](./Standalone-IAM) first — it describes what changes about the S3 data plane once identity lives outside the gateway — and [Standalone IAM setup](./Standalone-IAM-Setup) for the flags and environment variables these values map onto.

> [!NOTE]
> The IAM values live at the **top level** of `values.yaml`: `iam.*` for the gateway's IAM client, `iamServer.*` for the in-chart IAM service. They are not nested under `gateway`.

#### What the chart deploys

With `iamServer.enabled: true` and `iam.type: standalone`, the chart renders these additional objects (names shown for a release called `vgw`):

| Object | Name | Rendered when |
|---|---|---|
| Deployment | `vgw-versitygw-iam` | `iamServer.enabled` |
| Service (public control-plane API) | `vgw-versitygw-iam` | `iamServer.enabled` |
| Service (private mTLS endpoint) | `vgw-versitygw-iam-private` | `iamServer.enabled` and `iamServer.private.enabled` |
| PersistentVolumeClaim | `vgw-versitygw-iam-data` | `iamServer.enabled`, `storage.type: internal`, `persistence.enabled`, `persistence.create` |
| Certificate (IAM server, private listener) | `vgw-versitygw-iam-private-cert` | `iamServer.private.certificate.create` with no `existingSecret` |
| Certificate (gateway client) | `vgw-versitygw-iam-client-cert` | `iam.type: standalone`, `iam.standalone.certificate.create`, no `existingSecret` |
| NetworkPolicy | `vgw-versitygw-iam` | `networkPolicy.enabled` and `iamServer.enabled` |

- **The Deployment** runs the same image as the gateway with `VGW_BACKEND=iam` hardcoded. A readiness probe polls `GET /_/health` on the public port — that route is unauthenticated and registered ahead of rate limiting and auth. There is no liveness probe, and the private listener is never probed. With `storage.type: internal` the chart forces `strategy.type: Recreate`, so two ReplicaSets never write the same file store or collide on a `ReadWriteOnce` volume.
- **Two Services, deliberately split.** The public one carries the control-plane API (`aws iam create-user`, `list-roles`, `aws sts assume-role-with-web-identity`, …) and its type is configurable. The private one carries only the gateway control channel — `/private/derive-signing-key`, `/private/evaluate-policy`, `/private/resolve-identity`, `/private/resolve-principals`, `/private/version` — and is **always** `ClusterIP`, no matter what `iamServer.service.type` is set to.
- **The PersistentVolumeClaim** backs `storage.type: internal`. It is mounted at `/mnt/iam` (the whole volume, no `subPath`) and the container gets `VGW_IAM_DIR=/mnt/iam`. Note the contrast with `iam.type: internal` on the gateway, which uses the `iam` sub-path of the shared gateway data PVC.
- **The Certificates** are cert-manager resources. The server certificate's `dnsNames` default to the three in-chart private Service names (`vgw-versitygw-iam-private`, plus the same name suffixed with `.<namespace>.svc` and `.<namespace>.svc.cluster.local`). The client certificate is rendered even when `iamServer.enabled: false`, which is what you want when pointing at an external IAM service.

> [!NOTE]
> The chart's `ingress` and `httpRoute` templates only ever target the gateway Service and the `s3-api` / `admin` / `webui` port names. There is no Ingress or HTTPRoute support for either IAM Service. To reach the public IAM API from outside the cluster, set `iamServer.service.type` to `NodePort` or `LoadBalancer`, or write your own Ingress against the `<fullname>-iam` Service.

#### iamServer values

The chart's [`values.yaml`](https://github.com/versity/versitygw/blob/main/chart/values.yaml) lists every key; the rows below are the ones that carry non-obvious behavior.

| Key | Default | Meaning |
|---|---|---|
| `iamServer.enabled` | `false` | Deploy the standalone IAM service from this chart. Gates the Deployment, both Services, the PVC, the server Certificate and the IAM NetworkPolicy |
| `iamServer.replicaCount` | `1` | Deployment replicas. More than one requires `storage.type: vault` |
| `iamServer.strategy` | `{}` | Deployment strategy. Honored only with `storage.type: vault`; internal storage always forces `Recreate` and ignores this key |
| `iamServer.auth.existingSecret` | `""` | Secret holding `rootAccessKeyId` and `rootSecretAccessKey` for the IAM service's own root identity. Empty reuses the gateway's `auth` Secret |
| `iamServer.port` | `7070` | Public control-plane API port. Sets `VGW_PORT`, names the `iam-api` container port and the public Service port |
| `iamServer.quiet` | `false` | Sets `VGW_QUIET=true`, silencing stdout request logging |
| `iamServer.logLevel` | `silent` | `silent`, `debug` or `unsafe`. `VGW_LOG_LEVEL` is emitted only when it is not `silent` |
| `iamServer.disableOidcThumbprintAutofetch` | `false` | Sets `VGW_IAM_DISABLE_OIDC_THUMBPRINT_AUTOFETCH=true`, rejecting `CreateOpenIDConnectProvider` calls that omit `ThumbprintList` instead of fetching the thumbprint over an outbound TLS connection |
| `iamServer.oidc.disableThumbprintAutofetch` | `false` | Preferred replacement for `iamServer.disableOidcThumbprintAutofetch`; the legacy key remains supported |
| `iamServer.oidc.allowPrivateEndpoints` | `false` | Permits OIDC URLs resolving to private/loopback/link-local addresses and explicit ports while retaining TLS verification. Also permits metadata/internal SSRF targets, so pair it with restricted IAM administration and egress policy |
| `iamServer.oidc.allowInsecureTransport` | `false` | Permits HTTP and disables HTTPS hostname, CA-chain, and thumbprint verification. Intended only for a loopback sidecar; private/loopback URLs also require `allowPrivateEndpoints` |
| `iamServer.corsAllowOrigin` | `""` | Sets `VGW_CORS_ALLOW_ORIGIN`. Required before any browser — including the WebUI, which is served from another origin — can call the IAM API |
| `iamServer.tls.enabled` | `false` | Serve the public API over HTTPS. Mounts the Secret at `/certs`, sets `VGW_CERT`/`VGW_KEY`, and flips the readiness probe to `scheme: HTTPS` |
| `iamServer.tls.secretName` | `""` | Secret containing `tls.crt` and `tls.key`. Required when `tls.enabled`. There is no cert-manager automation for the public listener — bring your own |
| `iamServer.service.type` | `ClusterIP` | Type of the **public** Service only. The private Service is always `ClusterIP` |
| `iamServer.storage.type` | `internal` | `internal` (file-backed under `/mnt/iam`) or `vault` |
| `iamServer.private.enabled` | `true` | Serve the private mTLS control channel, render the private Service, and allow the gateway through the IAM NetworkPolicy. Note the default is `true`, so enabling `iamServer` alone already requires a private certificate |
| `iamServer.private.port` | `7443` | `VGW_IAM_PRIVATE_PORTS`, the `iam-private` container port, and the private Service port. Must differ from `iamServer.port` |
| `iamServer.private.certificate.create` | `false` | Provision the private listener's server certificate through cert-manager |
| `iamServer.private.certificate.existingSecret` | `""` | Use an existing Secret instead. Must contain `tls.crt`, `tls.key` **and** `ca.crt`. Wins over `create` when both are set |
| `iamServer.private.certificate.issuerRef` | `{}` | Passed through verbatim to the Certificate's `issuerRef`. `issuerRef.name` is required when creating |
| `iamServer.private.certificate.dnsNames` | `[]` | SANs for the server certificate. Empty defaults to the three in-chart private Service names |
| `iamServer.persistence.enabled` | `true` | Back `/mnt/iam` with a PVC. When `false` under internal storage the volume becomes an `emptyDir` and **all IAM data is lost on restart** |
| `iamServer.persistence.create` | `true` | Create the PVC. When `false`, `claimName` is required |
| `iamServer.persistence.claimName` | `""` | Use an existing claim. Empty derives `<fullname>-iam-data` |
| `iamServer.deploymentAnnotations` | `{}` | Annotations on the Deployment — the hook for a Secret-reloader controller |

The `iamServer.storage.vault.*` keys are a 1:1 rename of the `--vault-*` flags documented under [Standalone IAM setup](./Standalone-IAM-Setup). Two are chart-only: `existingSecret` supplies Vault auth material under the recognized keys `roleSecret` and `rootToken`, and `tlsExistingSecret` supplies Vault TLS material under `serverCert`, `clientCert` and `clientCertKey`. Every one of those key references is marked optional, so supply only what your auth method needs, and a literal PEM value in `storage.vault.serverCert` / `clientCert` / `clientCertKey` overrides the corresponding Secret key.

For a private HTTPS provider, keep transport verification enabled:

```yaml
iamServer:
  oidc:
    allowPrivateEndpoints: true
    allowInsecureTransport: false
```

For a plaintext provider bound to loopback as a sidecar in the IAM pod, both
relaxations are required:

```yaml
iamServer:
  oidc:
    allowPrivateEndpoints: true
    allowInsecureTransport: true
```

The IAM NetworkPolicy allows all egress by default. When private OIDC
endpoints are enabled, replace that broad egress with rules limited to the
provider's addresses and ports and deny cloud metadata endpoints. See
[Standalone IAM setup](./Standalone-IAM-Setup#private-and-isolated-oidc-providers)
for the complete TLS and SSRF implications.

Three things the chart deliberately does not offer for the IAM pod:

- No `iamServer.extraEnv`. The top-level `extraEnv` is applied to the gateway container only, so there is no way to inject arbitrary environment into the IAM pod.
- No IAM-specific `serviceAccount`, `image.pullSecrets`, `podSecurityContext` or `securityContext` — the top-level values are reused — and no `topologySpreadConstraints`.
- No `hostPath` persistence, and no way to configure a unix-socket private endpoint (the binary supports one; the chart provides no shared volume for it).

#### Gateway-side iam values

These configure the gateway's IAM client, whether it targets the in-chart IAM service or an external one:

| Key | Default | Meaning |
|---|---|---|
| `iam.enabled` | `false` | Master gate for all IAM settings on the gateway |
| `iam.type` | `internal` | `internal` (flat file inside the gateway pod) or `standalone` (delegate to a `versitygw iam` service) |
| `iam.standalone.endpoint` | `""` | `VGW_IAM_STANDALONE_ENDPOINT`. Empty auto-targets the in-chart private Service as `<private-service>:<iamServer.private.port>` |
| `iam.standalone.access` | `""` | Literal access key the gateway signs private calls with. Stored in Helm release history — prefer `credentials.existingSecret` |
| `iam.standalone.secret` | `""` | Literal secret key. Must be set together with `access`, or both left empty to sign as the gateway root account |
| `iam.standalone.credentials.existingSecret` | `""` | Secret holding the gateway's IAM client identity, emitted as `secretKeyRef` instead of literals |
| `iam.standalone.credentials.accessKeyKey` | `rootAccessKeyId` | Key within that Secret |
| `iam.standalone.credentials.secretKeyKey` | `rootSecretAccessKey` | Key within that Secret |
| `iam.standalone.defaultUid` | `0` | `VGW_IAM_STANDALONE_DEFAULT_UID`, always emitted |
| `iam.standalone.defaultGid` | `0` | `VGW_IAM_STANDALONE_DEFAULT_GID`, always emitted |
| `iam.standalone.defaultProjectId` | `0` | `VGW_IAM_STANDALONE_DEFAULT_PROJECT_ID`, always emitted |
| `iam.standalone.certificate.create` | `false` | Provision the gateway's mTLS client certificate through cert-manager |
| `iam.standalone.certificate.existingSecret` | `""` | Use an existing Secret instead. Must contain `tls.crt`, `tls.key` and `ca.crt`. Wins over `create` |
| `iam.standalone.certificate.issuerRef` | `{}` | Passed through to the Certificate. `issuerRef.name` is required when creating |

`iam.cacheDisable`, `iam.cacheTtl`, `iam.cachePrune` and `iam.debug` map straight onto `VGW_IAM_CACHE_DISABLE`, `VGW_IAM_CACHE_TTL`, `VGW_IAM_CACHE_PRUNE` and `VGW_IAM_DEBUG` — see [Multi-Tenant/IAM](./Multi-Tenant) and [Global Options](./Global-Options).

The three `default*` keys exist because the standalone IAM service has no concept of a POSIX identity: every account it resolves is handed to the gateway with the same uid, gid and project id, so with a POSIX backend all objects written through this gateway are owned by that one identity ([Standalone IAM setup](./Standalone-IAM-Setup) covers the consequences).

Switching `iam.type` to `standalone` also removes the gateway's `/mnt/iam` mount — the gateway no longer stores accounts at all.

#### mTLS between the gateway and the IAM service

The private endpoint requires mutual TLS in both directions, and each side loads the CA it trusts from **its own** certificate Secret:

| Side | Certificate Secret mounted at | Environment |
|---|---|---|
| IAM service | `/iam-private-certs` (read-only, mode `0440`) | `VGW_IAM_PRIVATE_CERT=/iam-private-certs/tls.crt`, `VGW_IAM_PRIVATE_CERT_KEY=/iam-private-certs/tls.key`, `VGW_IAM_PRIVATE_CLIENT_CA=/iam-private-certs/ca.crt` |
| S3 gateway | `/iam-client-certs` (read-only, mode `0440`) | `VGW_IAM_STANDALONE_CLIENT_CERT=/iam-client-certs/tls.crt`, `VGW_IAM_STANDALONE_CLIENT_CERT_KEY=/iam-client-certs/tls.key`, `VGW_IAM_STANDALONE_SERVER_CA=/iam-client-certs/ca.crt` |

Supply each certificate either through `certificate.existingSecret` (which always wins — when it is set the chart renders no Certificate resource at all) or through `certificate.create: true` with an `issuerRef`, on either or both sides.

> [!IMPORTANT]
> When both certificates are auto-provisioned, both `issuerRef`s must name the **same CA-type issuer** — an `Issuer` or `ClusterIssuer` of kind `CA`, or a Vault issuer. Only such an issuer populates `ca.crt` in the Secret it produces, which is what each side reads to verify its peer. ACME issuers such as Let's Encrypt do not, and the handshake will fail. The chart cannot check this: nothing validates the issuer's kind or that the two `issuerRef`s match.

With `iam.standalone.endpoint` left empty and `iamServer.enabled: true`, the auto-targeted private Service name is one of the default SANs on the auto-provisioned server certificate, so the two halves line up with no further configuration. Set `endpoint` explicitly only when pointing at an IAM service outside this release, in which case the certificate you supply must carry a SAN matching whatever host or IP you use.

Both processes read their mTLS material and credentials once, at startup. After rotating a certificate Secret, restart both Deployments, or install a reloader controller and wire it up through `deploymentAnnotations` and `iamServer.deploymentAnnotations`.

#### Example: gateway and IAM service with internal file storage

The simplest complete deployment: one gateway, one IAM service on a PVC-backed file store, and cert-manager issuing both halves of the mTLS pair from a shared CA.

Prerequisites: cert-manager installed, a **CA-type** `ClusterIssuer` named `versitygw-internal-ca`, and a Secret `versitygw-root` containing `rootAccessKeyId` and `rootSecretAccessKey`.

```yaml
# values.yaml
auth:
  existingSecret: versitygw-root      # keys: rootAccessKeyId, rootSecretAccessKey

gateway:
  backend:
    type: posix
    args: /mnt/data

persistence:
  enabled: true
  size: 50Gi

iam:
  enabled: true
  type: standalone
  standalone:
    endpoint: ""                      # empty auto-targets vgw-versitygw-iam-private:7443
    certificate:
      create: true
      issuerRef:
        group: cert-manager.io
        kind: ClusterIssuer
        name: versitygw-internal-ca   # must be the same CA-type issuer as below

iamServer:
  enabled: true
  private:
    certificate:
      create: true
      issuerRef:
        group: cert-manager.io
        kind: ClusterIssuer
        name: versitygw-internal-ca
```

Everything else is left at its default: internal storage on a 1 Gi PVC, one replica, private port `7443`, and a `ClusterIP` public Service on `7070`. That the public IAM port matches the gateway's is harmless — they are separate pods and separate Services. To manage users, port-forward the public IAM Service:

```bash
helm install vgw oci://ghcr.io/versity/versitygw/charts/versitygw -f values.yaml
kubectl port-forward svc/vgw-versitygw-iam 7070:7070
```

#### Example: gateway and IAM service with Vault storage

Vault storage removes the IAM service's local state, which is what allows more than one replica. This example also gives the IAM service its own root identity, separate from the gateway's, and brings its own certificates rather than using cert-manager.

| Secret | Required keys |
|---|---|
| `versitygw-root`, `versitygw-iam-root` | `rootAccessKeyId`, `rootSecretAccessKey` |
| `versitygw-vault-auth` | `roleSecret` and/or `rootToken` |
| `versitygw-vault-tls` | `serverCert`, `clientCert`, `clientCertKey` |
| `versitygw-iam-client-tls`, `versitygw-iam-server-tls` | `tls.crt`, `tls.key`, `ca.crt` — both signed by the same CA |
| `versitygw-iam-public-tls` | `tls.crt`, `tls.key` |

Shown as a delta from the previous example:

```yaml
# values.yaml
replicaCount: 3

gateway:
  backend:
    type: s3
    args: "--access AKIAEXAMPLE --secret s3cr3t --endpoint https://s3.upstream.example.com"

persistence:
  enabled: false                       # stateless backend plus external IAM

iam:
  standalone:
    credentials:
      existingSecret: versitygw-iam-root       # required because iamServer.auth.existingSecret is set
    certificate:
      existingSecret: versitygw-iam-client-tls

iamServer:
  replicaCount: 3                      # permitted only with vault storage
  auth:
    existingSecret: versitygw-iam-root
  storage:
    type: vault
    vault:
      endpointUrl: https://vault.vault.svc:8200
      roleId: 1a2b3c4d-5e6f-7081-92a3-b4c5d6e7f809
      existingSecret: versitygw-vault-auth       # roleSecret and/or rootToken
      tlsExistingSecret: versitygw-vault-tls     # serverCert / clientCert / clientCertKey
  persistence:
    enabled: false                     # ignored with vault storage; no PVC is created
  private:
    certificate:
      existingSecret: versitygw-iam-server-tls   # tls.crt / tls.key / ca.crt
  tls:
    enabled: true
    secretName: versitygw-iam-public-tls
```

Several Vault misconfigurations are not caught at template time and fail at startup instead — a client certificate without a server certificate, a half-configured client key pair, an auth Secret with neither an AppRole pair nor a root token, and mismatched auth and storage namespaces. [Standalone IAM setup](./Standalone-IAM-Setup) quotes each message.

#### Gotchas

The chart validates invalid combinations at template time, so `helm install` and `helm template` fail immediately rather than producing a Deployment that crash-loops. Each row is the exact message you get; the IAM-server rows only fire when `iamServer.enabled: true`.

| Side | Invalid combination | Message |
|---|---|---|
| IAM server | | `iamServer.storage.type must be either internal or vault` |
| IAM server | `replicaCount > 1` with `storage.type: internal` | `iamServer.replicaCount > 1 requires iamServer.storage.type=vault; the internal file store does not coordinate concurrent writers` |
| IAM server | internal storage, persistence enabled, `persistence.create: false`, no `claimName` | `iamServer.persistence.claimName is required when iamServer.persistence.create is false` |
| IAM server | | `iamServer.storage.vault.endpointUrl is required when iamServer.storage.type=vault` |
| IAM server | `private.enabled` (the default) with neither certificate source | `iamServer.private.enabled requires either iamServer.private.certificate.create=true or iamServer.private.certificate.existingSecret` |
| IAM server | | `iamServer.private.certificate.issuerRef.name is required when creating the IAM server certificate` |
| IAM server | | `iamServer.private.port must differ from iamServer.port` |
| IAM server | | `iamServer.tls.secretName is required when iamServer.tls.enabled=true` |
| IAM server | | `iamServer.logLevel must be one of silent, debug, or unsafe` |
| Gateway | `replicaCount > 1` with `iam.type: internal` | `replicaCount > 1 cannot use iam.type=internal because the file store does not coordinate concurrent writers; use standalone or another external IAM backend` |
| Gateway | `replicaCount > 1`, `persistence.enabled: false`, POSIX backend | `Multiple replicas with a POSIX backend require persistence.enabled=true. If using a stateless backend (e.g. S3 or Azure) and external IAM, persistence can be disabled.` |
| Gateway | | `gateway.logLevel must be one of silent, debug, or unsafe` |
| Gateway | | `iam.type=standalone requires either iam.standalone.endpoint or iamServer.enabled=true` |
| Gateway | in-chart server with `iamServer.private.enabled: false` and no explicit endpoint | `in-chart standalone IAM requires iamServer.private.enabled=true; otherwise set iam.standalone.endpoint explicitly` |
| Gateway | endpoint that is not `host:port` — a unix socket path, for instance | `iam.standalone.endpoint must be a host:port TCP address; the chart does not provide a shared volume for Unix sockets` |
| Gateway | `iam.type: standalone` with neither client certificate source | `a standalone IAM TCP endpoint requires iam.standalone.certificate.create=true or iam.standalone.certificate.existingSecret` |
| Gateway | | `iam.standalone.certificate.issuerRef.name is required when creating the IAM client certificate` |
| Gateway | only one of `iam.standalone.access` / `.secret` set | `iam.standalone.access and iam.standalone.secret must be set together, or both left empty to use the root credentials` |
| Gateway | | `iam.standalone.credentials.existingSecret cannot be combined with literal iam.standalone.access/secret values` |
| Gateway | `credentials.existingSecret` with an empty key name | `iam.standalone.credentials.accessKeyKey and secretKeyKey are required when credentials.existingSecret is set` |
| Gateway | | `in-chart IAM with iamServer.auth.existingSecret requires iam.standalone.credentials.existingSecret (normally the same Secret)` |

A bracketed IPv6 endpoint such as `[fd00::1]:7443` passes the endpoint check; a unix socket path does not.

One more guard is easy to trip on an IAM-server-only install. The Secret template always requires gateway credentials — `auth.accessKey is required when auth.existingSecret is not set` — even when you only want the IAM service, because the IAM Deployment falls back to the same Secret for its root identity. Set `auth.existingSecret` (or `auth.accessKey`/`auth.secretKey`) regardless.

Things the chart accepts but that will still surprise you:

- `iamServer.persistence.enabled: false` with internal storage swaps the PVC for an `emptyDir`. Every user, role, policy and OIDC provider disappears when the pod restarts.
- `iamServer.strategy` is silently ignored under internal storage — `Recreate` is forced.
- Enabling `iamServer` without `iamServer.corsAllowOrigin` leaves the IAM API unusable from a browser, including the [WebGUI](./WebGUI). CLI and SDK clients are unaffected.
- The IAM and STS APIs sign against region `us-east-1` only. The chart never sets `VGW_REGION` on the IAM pod, and `gateway.region` does not apply to it.
- The gateway does **not** crash-loop when the IAM service is unreachable at startup: it retries for 30 seconds and then logs a warning. An incompatible *private protocol version*, however, is fatal — which is why you upgrade the IAM service before the gateways.

### Log level and debug output

`gateway.logLevel` and `iamServer.logLevel` both default to `silent` and accept `silent`, `debug` or `unsafe` — see [Debugging](./Debugging), including why `unsafe` has no place in a cluster whose pod logs are shipped anywhere. Both keys are validated at template time, and `VGW_LOG_LEVEL` is emitted only when the value is not `silent`.

The older boolean `gateway.debug` is deprecated but still honored: it only takes effect while `gateway.logLevel` is still `silent`, and it maps to `VGW_LOG_LEVEL=debug`. There is no `iamServer.debug` equivalent — set `iamServer.logLevel` directly. `iam.debug` is a different switch entirely: it sets `VGW_IAM_DEBUG` for IAM-specific tracing on the gateway and is independent of both log levels.

### Network policies

`networkPolicy.enabled` (default `false`) renders a NetworkPolicy for the gateway, and a second one for the IAM server when `iamServer.enabled` is also set. Both allow all egress and set `policyTypes: [Ingress, Egress]`. `networkPolicy.allowIngressFromNamespaces` and `networkPolicy.allowIngressFromPods` are plain label maps, used directly as `matchLabels`:

| Configuration | Resulting ingress rule |
|---|---|
| Both set | A single peer carrying both a `namespaceSelector` and a `podSelector` — a source pod must match **both** |
| Namespaces only | One `namespaceSelector` peer |
| Pods only | One `podSelector` peer, scoped to this release's namespace |
| Neither | `ingress: []` — **deny all ingress** |

> [!WARNING]
> The empty case is a behavior change: earlier chart versions emitted an allow-shaped rule when neither selector was configured. Enabling `networkPolicy` with no selectors now makes the S3 API unreachable and, with `iamServer.enabled`, the public IAM API too. Configure at least one selector:
> ```yaml
> networkPolicy:
>   enabled: true
>   allowIngressFromNamespaces:
>     kubernetes.io/metadata.name: ingress-nginx
> ```

The IAM policy always contains one rule you do not configure: this release's gateway pods are permitted to reach the `iam-private` port, and only that port, while configured peers are allowed on all ports. The bare deny fallback is emitted only when `iamServer.private.enabled` is `false`, since otherwise that gateway rule is already there.

### TLS with cert-manager

To serve HTTPS, enable TLS and let cert-manager provision a certificate automatically. Requires cert-manager to be installed and a `ClusterIssuer` configured:

```yaml
# values.yaml
auth:
  existingSecret: versitygw-creds

gateway:
  backend:
    type: posix

iam:
  enabled: true

admin:
  enabled: true
  port: 7071

webui:
  enabled: true
  port: 8080
  apiGateways:
    - https://s3.example.com
  adminGateways:
    - https://s3-admin.example.com

persistence:
  enabled: true

tls:
  enabled: true

certificate:
  create: true
  dnsNames:
    - s3.example.com
    - s3-admin.example.com
    - versitygw.example.com
  issuerRef:
    group: cert-manager.io
    kind: ClusterIssuer
    name: letsencrypt-production

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: s3.example.com
      paths:
        - path: /
          pathType: Prefix
          servicePort: s3-api
    - host: s3-admin.example.com
      paths:
        - path: /
          pathType: Prefix
          servicePort: admin
    - host: versitygw.example.com
      paths:
        - path: /
          pathType: Prefix
          servicePort: webui
  tls:
    - secretName: versitygw-tls
      hosts:
        - s3.example.com
        - s3-admin.example.com
        - versitygw.example.com
```

```bash
helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
  -f values.yaml
```

### Horizontal scaling

When using a shared filesystem (ReadWriteMany PVC, e.g. NFS or a CSI driver that supports RWX), multiple replicas can be deployed for increased throughput. All replicas share the same data directory transparently.

Identity, however, has to move out of the gateway pods first. `iam.type: internal` is rejected above one replica — its flat file store does not coordinate concurrent writers — so scale with [standalone IAM](#standalone-iam-service), as below, or with another external IAM backend configured through `extraEnv`. The IAM service itself stays at one replica here, because it is using its own internal file store; switch `iamServer.storage.type` to `vault` to scale both tiers.

```yaml
# values.yaml
replicaCount: 3

auth:
  existingSecret: versitygw-creds

gateway:
  backend:
    type: posix

iam:
  enabled: true
  type: standalone      # internal IAM is not permitted above one replica
  standalone:
    certificate:
      create: true
      issuerRef: {group: cert-manager.io, kind: ClusterIssuer, name: versitygw-internal-ca}

iamServer:
  enabled: true         # one replica on its own internal file store
  private:
    certificate:
      create: true
      issuerRef: {group: cert-manager.io, kind: ClusterIssuer, name: versitygw-internal-ca}

admin:
  enabled: true

webui:
  enabled: true
  apiGateways:
    - http://s3.example.com
  adminGateways:
    - http://s3-admin.example.com

persistence:
  enabled: true
  accessMode: ReadWriteMany
  size: 100Gi

affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: versitygw
          topologyKey: kubernetes.io/hostname
```

```bash
helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
  -f values.yaml
```

> **Note:** Using `ReadWriteOnce` with multiple replicas requires all pods to be scheduled on the same node. Use `ReadWriteMany` for true multi-node horizontal scaling, but this is only compatible with underlying storage systems that are consistent across nodes.

### Pinning a specific version

By default the chart uses the `latest` container image tag. For production deployments, always pin a specific version:

```bash
helm install versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
  --set image.tag=v1.2.0 \
  --set auth.existingSecret=versitygw-creds \
  --set gateway.backend.type=posix \
  --set persistence.enabled=true \
  --set admin.enabled=true \
  --set webui.enabled=true
```

To upgrade:

```bash
helm upgrade versitygw oci://ghcr.io/versity/versitygw/charts/versitygw \
  --reuse-values \
  --set image.tag=v1.3.0
```

Available chart versions are listed on the [GitHub packages page](https://github.com/versity/versitygw/pkgs/container/versitygw%2Fcharts%2Fversitygw/versions?filters%5Bversion_type%5D=tagged).

See the [chart's `values.yaml`](https://github.com/versity/versitygw/blob/main/chart/values.yaml) for the full list of configuration parameters.

---

## See Also

- [Standalone IAM](./Standalone-IAM)
- [Standalone IAM setup and gateway integration](./Standalone-IAM-Setup)
- [Admin APIs](./Admin-APIs)
- [WebGUI](./WebGUI)
- [TLS](./TLS)
- [Troubleshooting](./Troubleshooting)
