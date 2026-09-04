Welcome to the versitygw wiki!

_This guide is intended to help both users and developers getting started with versitygw.<br>Please open an issue if you find any bugs in the gateway or documentation or to request a new feature._

The Versity S3 Gateway: A High-Performance Open Source S3 to Storage System Translator

### Goals

A simple to deploy S3 gateway service that scales to meet any workload demands. From a simple local S3 dev server to a high throughput enterprise cluster service, the versitygw gateway should meet all workload needs.

Flexible licensing to encourage community adoption and contributions.

A nice backend storage abstraction layer to allow for adding S3 functionality to any storage system.

### Mailing List
Keep up to date with latest gateway announcements by signing up to the [versitygw mailing list](https://www.versity.com/products/versitygw#signup).

### Need help?
Ask questions in the [community discussions](https://github.com/versity/versitygw/discussions).
<br>
Open a bug report or feature request on [versitygw Issues](https://github.com/versity/versitygw/issues/new/choose).
<br>
Contact [Versity Sales](https://www.versity.com/contact/) to discuss enterprise support.

### Background

The Versity Gateway serves as a bridge between S3 clients and general storage systems. It enables applications to interact with file based and other storage using familiar S3 operations, allowing for easy integration and compatibility. Built from scratch in Go, a highly efficient programming language known for its performance and scalability, the Versity Gateway leverages Go's benefits to deliver exceptional speed and efficiency.

* The Versity Gateway is designed to meet the community's need for a reliable open source, high-performance object translation tool

* The Versity Gateway provides storage translations for S3-based applications, enabling compatibility with other storage systems and offering scalability for demanding workloads

* The open source Versity Gateway is an Apache 2.0 licensed open source project

* Collaborators include Los Alamos National Laboratory and the Pawsey Supercomputing Research Centre

* Versity invites the community to contribute to the Versity Gateway's development, growth, and enhancement

### Identity and Access Management
The gateway can authenticate and authorize against several IAM backends. The [Standalone IAM Service](./Standalone-IAM) is a separate `versitygw iam` process serving an AWS-compatible IAM and STS API, an alternative to the built-in account directories described in [Multi Tenant/IAM](./Multi-Tenant). It can host the WebGUI itself, for deployments with no S3 gateway.

### WebGUI
Get more details on the new WebGUI preview feature here: [WebGUI](./WebGUI)

![admin-explorer](https://github.com/user-attachments/assets/e99db171-2c72-4d0f-8c8d-480a56e1c8a1)
