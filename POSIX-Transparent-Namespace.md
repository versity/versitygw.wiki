# POSIX Transparent Namespace: Keeping Your Data Accessible

## Overview

One of the distinguishing design decisions in VersityGW's POSIX backend is how it maps S3 object names to the underlying filesystem. Rather than storing objects in an opaque, gateway-specific format, VersityGW translates object keys directly into filesystem paths. An object stored as `reports/2026/january.csv` in a bucket becomes exactly that relative path on the POSIX filesystem — no encoding, no indirection, no proprietary layout.

This transparency has meaningful implications for administrators who need to maintain control over their data beyond what the S3 API alone provides.

## Direct Path Mapping

When a client uploads an object through the S3 API, VersityGW creates the corresponding directory hierarchy and file on the POSIX backend verbatim. The mapping is straightforward:

| S3 Object Key | POSIX Path (relative to bucket root) |
|---|---|
| `file.txt` | `file.txt` |
| `logs/app/2026-03-01.log` | `logs/app/2026-03-01.log` |
| `backups/db/snapshot.tar.gz` | `backups/db/snapshot.tar.gz` |

This means that anyone with POSIX access to the storage system can browse, read, and manage the data using familiar tools — `ls`, `find`, `rsync`, `cp`, and so on — without any knowledge of the gateway or its configuration.

## Benefits for Administrators

### Accessibility to Other Applications

Because files exist at predictable, human-readable paths, any application that can access the underlying filesystem can work with the data directly. Backup utilities such as `rsync`, `tar`, or enterprise backup agents can back up and restore data without needing S3 API support or gateway involvement. Monitoring tools, log collectors, virus scanners, and archival pipelines can all operate on the primary namespace without modification.

This eliminates a common problem with purpose-built object stores: the data is only reachable through a single proprietary interface. With VersityGW's POSIX backend, the S3 API is one path to the data — not the only path.

### Familiar Namespace for Administrators

Administrators accustomed to POSIX environments can apply their existing knowledge directly. Meatadata can be inspected with `ls`, and files can be located with `find`. There is no need to translate between an object key and an internal identifier to perform routine maintenance or investigation.

Background tasks such as custom retention scripts, compliance exports, or integration with HPC workloads can be implemented directly against the POSIX namespace without requiring S3 API calls or gateway coordination.

### No Vendor Lock-in at the Data Layer

Because the data is stored as ordinary files, migration away from or alongside VersityGW requires no data transformation. The files are simply files. If the gateway is decommissioned or replaced, the data remains intact and immediately accessible to whatever replaces it.

## Redundancy Considerations

The primary trade-off of this direct mapping approach is that objects stored on a POSIX backend are not erasure-encoded the way data is in many purpose-built distributed object stores. A single file represents a single copy of an object.

However, this does not mean the data is unprotected. The POSIX backend is intended to be deployed on storage systems that provide their own redundancy at the block or filesystem level:

- **Hardware RAID** (e.g., RAID 5, RAID 6, RAID 10) provides device-level fault tolerance with no changes to the filesystem or gateway.
- **Software RAID** via `mdadm`, `lvm`, or similar tools offers comparable protection without dedicated hardware.
- **ZFS** provides built-in data integrity checksumming, support for mirrored and RAIDZ vdevs, and automatic self-healing. See [ZFS Use Case](./ZFS-Use-Case) for a detailed discussion of deploying VersityGW on ZFS.
- **Enterprise NAS or SAN systems** with their own redundancy, snapshotting, and replication features can serve as the backend while the gateway presents the S3 interface to clients.

In short, block- and filesystem-level redundancy replaces erasure coding, and the choice of underlying storage determines the durability characteristics of the deployment.

## Summary

VersityGW's POSIX backend stores objects as ordinary files with predictable paths, giving administrators direct access to their data through standard POSIX tools. This keeps the data in a familiar, accessible format that backup utilities and other applications can consume without gateway involvement. Durability is achieved through the reliability of the underlying storage system — RAID, ZFS, or similar — rather than erasure coding within the gateway itself. The result is an S3-compatible interface layered over a namespace that administrators can inspect, manage, and protect using the tools they already know.
