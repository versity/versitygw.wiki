# VersityGW Documentation

VersityGW is a high-performance, Apache-2.0-licensed translation service that
exposes an S3-compatible API over POSIX filesystems, ScoutFS, Azure Blob
Storage, other S3 services, and custom backends.

Use this wiki to deploy a gateway, configure access and operational services,
or extend the project in Go.

## Get started

| Goal | Start here |
|---|---|
| Run a local filesystem-backed gateway | [Quickstart](./Quickstart) |
| Check supported platforms and prerequisites | [System Requirements](./System-Requirements) |
| Install a release | [Linux Installation](./Linux-Install) |
| Understand command placement and startup | [Workflow](./Workflow) |
| Configure global listeners and services | [Global Options](./Global-Options) |
| Configure an S3 client | [Example Client Configurations](./S3-Client-Configuration) |
| Diagnose a failure | [Troubleshooting](./Troubleshooting) |

## Storage backends

| Backend | Use case |
|---|---|
| [POSIX](./POSIX-Backend) | Transparent filesystem namespace with extended-attribute or sidecar metadata |
| [ScoutFS](./ScoutFS-Backend) | ScoutFS-specific multipart and archive integration |
| [S3 proxy](./S3-Backend) | Translate and proxy requests to another S3 service |
| [Azure Blob](./AzureBlob-Backend) | Store S3 objects in Azure containers and blobs |
| [Plugin](./Plugin-Backend) | Load an out-of-tree Go backend plugin |

## Access and application features

- [Access Control / IAM](./Multi-Tenant) introduces built-in identity
  backends; [Standalone IAM](./Standalone-IAM) provides the separate
  AWS-compatible IAM and STS service.
- [Bucket Policies](./Bucket-Policies), [Identity Policies](./IAM-Policies),
  and [Policy Conditions](./Policy-Conditions) document authorization.
- [Static Website Hosting](./Static-Website-Hosting) serves public bucket
  content with index pages, errors, redirects, and CORS.
- [WebGUI](./WebGUI) provides browser-based administration and object
  management.
- [S3 RDMA](./S3-RDMA) documents accelerated cuObject and hipObject
  transfers.

## Operate a deployment

- [TLS](./TLS), [Virtual Host Addressing](./VHost), and
  [Load Balancing](./Load-Balancing)
- [Metrics](./Metrics), [Access Logging](./S3-server-access-log), and
  [Event Notifications](./Events-Notifications)
- [Admin APIs](./Admin-APIs) and [Health Checks](./HealthCheck)
- [Docker and Helm](./Docker)
- [AWS S3 Incompatibilities](./Incompatibilities-With-AWS-S3)

## Develop and contribute

- [Contributing Changes](./Contributing-Changes)
- [Embedding VersityGW](./Embedding-VersityGW)
- [Adding a Backend](./Adding-A-New-Backend)
- [Writing a Plugin Backend](./Plugin-Developer)
- [Project Testing](./Testing), [Running Tests](./Running-Test-Suite), and
  [Integration Test Suites](./Integration-Tests)
- [Debugging and Profiling](./Debugging)

The code lives at
[github.com/versity/versitygw](https://github.com/versity/versitygw).
Use [GitHub Discussions](https://github.com/versity/versitygw/discussions)
for questions and
[GitHub Issues](https://github.com/versity/versitygw/issues/new/choose) for
bugs and feature requests.

# WebGUI / System Management / Object Explorer
Simple and intuitive WebGUI<br>
![admin-explorer](https://github.com/user-attachments/assets/e99db171-2c72-4d0f-8c8d-480a56e1c8a1)