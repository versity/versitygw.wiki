# Docker containers for releases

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
- Optional: [cert-manager](https://cert-manager.io/) for automatic TLS certificate provisioning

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

When using a shared filesystem (ReadWriteMany PVC, e.g. NFS or a CSI driver that supports RWX), multiple replicas can be deployed for increased throughput. All replicas share the same data and IAM directories transparently:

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
