# Troubleshooting

## Debug Output

For detailed request/response/signature diagnostics, raise the debug logger's verbosity with the `--log-level` flag (or `VGW_LOG_LEVEL`): `debug` logs each request and response with credentials, tokens and signatures masked, `unsafe` masks nothing and prints them in the clear. The AWS Signature V4 canonical string and string-to-sign — the two values needed to diagnose a signature mismatch — are printed only at `unsafe`, never at plain `debug`.

This is intended for triaging authentication failures, signature mismatches, and unexpected client behavior. It should **not** be enabled in production due to the volume of output it generates.

### Example debug output

Sample taken at `--log-level=unsafe` — at `debug` the canonical string and string-to-sign are absent.

```
[URL]: http://127.0.0.1:7070/
┌─────────────────────────────────────────────────[ REQUEST HEADERS ]──────────────────────────────────────────────────┐
│ Host                 : 127.0.0.1:7070                                                                                │
│ User-Agent           : aws-cli/2.32.6 ...                                                                            │
│ X-Amz-Date           : 20260303T214033Z                                                                              │
│ X-Amz-Content-Sha256 : e3b0c44298fc1c149afbf4c8996fb924...                                                          │
│ Authorization        : AWS4-HMAC-SHA256 Credential=test/20260303/us-east-1/s3/aws4_request, ...                      │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
[DEBUG]: Request Signature:
---[ CANONICAL STRING  ]-----------------------------
GET
/

host:127.0.0.1:7070
x-amz-content-sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
x-amz-date:20260303T214033Z

host;x-amz-content-sha256;x-amz-date
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
---[ STRING TO SIGN ]--------------------------------
AWS4-HMAC-SHA256
20260303T214033Z
20260303/us-east-1/s3/aws4_request
515b5353210d091e085a5dfe79a66e03b4ce84acdd7c6ed5a420a60f08f979b6
-----------------------------------------------------
┌─────────────────────────────────────────────────[ RESPONSE HEADERS ]─────────────────────────────────────────────────┐
│ Content-Length               : 459                                                                                   │
│ Content-Type                 : application/xml                                                                       │
│ Server                       : VERSITYGW                                                                             │
│ Access-Control-Allow-Origin  : *                                                                                     │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
───────────────────────────────────────────────────[ RESPONSE BODY ]────────────────────────────────────────────────────
<?xml version="1.0" encoding="UTF-8"?>
<ListAllMyBucketsResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">...</ListAllMyBucketsResult>
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
13:40:33 | vgw | 200 |    4.868708ms | 127.0.0.1 | GET | / | - |
```

The canonical string and string-to-sign are especially useful for diagnosing `SignatureDoesNotMatch` errors — compare these values against what your S3 client is computing to identify discrepancies in credentials, region, or clock skew; the standalone IAM service, unlike the S3 API, never returns them in its error body, so `--log-level=unsafe` is the only way to obtain them there.

See [Debugging](./Debugging) for the level reference, the masking rules, and additional debug and profiling options.

---

## Startup Issues

Most startup issues will print an associated error message to stdout. Common causes include:

- **Invalid credentials**: ensure `--access` and `--secret` (or their environment variable equivalents) are set correctly.
- **Port already in use**: another process may be listening on the configured port. Use `--port` to change the listen address.
- **Backend path not accessible**: for POSIX backends, verify the root directory exists and the process has read/write permissions.
- **TLS misconfiguration**: if `--cert` or `--key` are provided, both must be valid PEM-encoded files and both must be specified together.

---

## Authentication Errors

### `SignatureDoesNotMatch`

This error means the request signature computed by the client does not match what the gateway computed. Common causes:

- **Wrong access key or secret key** — verify the credentials configured in the S3 client match the `--access` and `--secret` values used to start the gateway.
- **Clock skew** — AWS Signature V4 requires the client and server clocks to be within 15 minutes of each other. Ensure both systems are synchronized (e.g. via NTP).
- **Wrong region** — the region configured in the S3 client must match the `--region` option used to start the gateway (default: `us-east-1`).
- **Wrong endpoint URL** — path style vs. virtual host style addressing must match the client configuration. See [VHost](./VHost) for virtual hosting setup.

Enable `--log-level=unsafe` to view the canonical string and string-to-sign on both sides and compare them to isolate the mismatch.

### `InvalidAccessKeyId`

The access key in the request was not recognized. Check that the client is using the correct access key and that it matches the `--access` value (for the root user) or a configured IAM user account.

With `--iam-standalone-endpoint` set, only the IAM service's `NoSuchIdentity` and `InvalidToken` answers are translated into `InvalidAccessKeyId` and `InvalidToken` for the client; every other private-endpoint failure is deliberately reported as `InternalError` (HTTP 500), so that a gateway misconfiguration is never misreported as the access key not existing. If clients see `InternalError` on every authenticated request, check the gateway's stderr for an `[INTERNAL ERROR]: iam standalone: …` line and work through the table below.

---

## Standalone IAM service

Failure modes specific to the `versitygw iam` process and to an S3 gateway started with `--iam-standalone-endpoint`. See [Standalone IAM](./Standalone-IAM) for the architecture, and [Standalone IAM Setup](./Standalone-IAM-Setup) for the flags referenced here and for the startup-validation tables that carry the exact error strings.

| Symptom | Cause | Fix |
|---|---|---|
| The IAM service prints its startup banner and then exits. | The banner prints before any listener binds, so seeing it is not evidence that the service came up. The error printed after it is the real failure — most often private-listener validation, e.g. a TCP `--private-ports` address without the certificate trio. | Read the error printed after the banner and look it up in the IAM service startup-validation table in [Standalone IAM Setup](./Standalone-IAM-Setup). |
| The gateway exits with a private-protocol version message naming the version each side speaks. | The two builds disagree on the private protocol: a gateway refuses a service older than the version it speaks, and a service refuses a gateway older than the minimum it serves. Either skew is retried for 30 s, since a rolling upgrade can resolve it, and is fatal after that. | Upgrade the standalone IAM service before the S3 gateways; the message names which side is behind. |
| The gateway exits with `iam standalone: no X-Vgw-Private-Protocol header on the <status> response from <path> at "<endpoint>": not a versioned IAM service`. | Something that is not a versioned IAM service is answering on that address — commonly a reverse proxy's error page, or the service's public `--port` instead of its private one. | Point `--iam-standalone-endpoint` at an address given to `--private-ports`, not at the public `--port`, and remove any proxy that terminates or rewrites the private channel. |
| The gateway pauses about 30 seconds at startup, warns that it could not verify the IAM service, and starts anyway; or it warns within about a second and then fails every non-root S3 request with `InternalError` plus `[INTERNAL ERROR]: iam standalone: /private/derive-signing-key returned 403: …`. | The three outcomes differ by timing: an *unreachable* service is retried for 30 s, then warned about, and the gateway starts; an *incompatible* one is fatal after the same 30 s; a *definitive rejection* (403 on `/private/version`) is never retried, so it appears in about a second and the gateway still starts. | If unreachable, check the socket path or TCP address, the socket's permissions (`--private-socket-perm`), and that the gateway's user can reach it. If rejected, set `--iam-standalone-access` / `--iam-standalone-secret` to the IAM service's `--access` / `--secret`; left empty they fall back to the gateway's own `--access` / `--secret`, so the two processes must then share root credentials. |
| The gateway warns after 30 s that it could not verify the IAM service, every subsequent authenticated S3 request fails with `InternalError`, and the gateway's stderr shows a TLS handshake failure. | The mTLS handshake is being rejected — a certificate not signed by the CA the peer was given, or a server certificate whose SAN does not match the host in `--iam-standalone-endpoint`. Missing client mTLS material is caught earlier: that check runs before any connection attempt, so it exits immediately with no 30 s wait. | Check both chains and the endpoint SAN; see [Standalone IAM Setup](./Standalone-IAM-Setup). |
| Every private request fails with `SignatureDoesNotMatch` even though both sides have the same root credential, and the private endpoint is on port 443. | The signer strips the default port from the signed host while the wire `Host` header keeps `:443`, so the two canonicalizations differ. | Do not put the private endpoint on port 443. Any other port, e.g. 7443, is fine. |
| The IAM service starts but every request fails with `vault 403 permission denied on path "…". check KV mount path and policy.` | The AppRole's policy does not cover the KV v2 path the service is using. | Check `--vault-mount-path` (default `kv-v2`), `--vault-secret-storage-path` (default `iam`) and `--vault-auth-method` (default `approle`) against the Vault policy. See [IAM Vault](./IAM-Vault). |
| The gateway warns at startup that `--chuid/--chgid` was requested `but the gateway runs as euid <euid>/egid <egid>`, and then every `CreateBucket` and every object write fails with `InternalError` (HTTP 500), the log showing `chown <bucket> to <uid>:<gid>: operation not permitted: --chuid/--chgid need a privileged gateway, but this one runs as euid <euid>/egid <egid>` (object writes wrap the same text as `set temp file ownership: …`). | Under standalone IAM every account, root included, carries the process-wide `--iam-standalone-default-uid` / `--iam-standalone-default-gid` (both default to `0`) and bucket ownership is fixed to root, so an unprivileged gateway is asked to chown every new bucket and every object to uid/gid 0. | Set `--iam-standalone-default-uid` / `--iam-standalone-default-gid` to ids the gateway can actually chown to — its own euid/egid skips the chown entirely — or drop `--chuid`/`--chgid`, or give the gateway `CAP_CHOWN`. A failed `CreateBucket` cleans up after itself, so the bucket name can simply be retried once the ids are fixed. |
| `PutBucketPolicy` fails with `MalformedPolicy` (HTTP 400) and the message `Invalid principal in policy`, even though the named identity exists. | Under standalone IAM a bucket-policy principal must be a principal ARN in account `000000000000`, validated through the IAM service. An access key id, a bare user name, a wildcard inside an ARN, an ARN missing a pathed user's IAM path, a wrong-case name, and an ARN for another account or partition all fail. An unreachable IAM service is reported as the IAM-service failure itself, not as `MalformedPolicy`. | Write the identity's ARN — `"Principal": {"AWS": "arn:aws:iam::000000000000:user/alice"}`, a role ARN for every session of a role, or an assumed-role ARN for one session. See [Bucket Policies](./Bucket-Policies) for the accepted forms. ACL grantees are unaffected: they remain access key IDs, and a session key can never be a grantee or a bucket owner — see [Standalone IAM](./Standalone-IAM). |
| The WebUI's IAM navigation never appears when the WebUI is served from a different origin than the IAM service, and an `OPTIONS` preflight against the IAM API answers `302` to `https://www.versity.com/products/versitygw/` with no `Access-Control-*` headers. | The IAM service registers its CORS middleware only when an allowed origin is configured, so the browser is blocked before the real request is ever sent. | Start the IAM service with `--cors-allow-origin` set to the WebUI's own origin. It is a global flag, so it goes before `iam`. See [WebGUI](./WebGUI) for the preflight details. |
| OIDC provider creation fails with `OpenIdIdpCommunicationError` for an in-cluster or RFC 1918 issuer. | The secure default blocks private/loopback/link-local addresses, or the private issuer's TLS certificate is not trusted. | Enable `--oidc-allow-private-endpoints` only for an intended internal IdP. Keep HTTPS enabled and supply an independently verified `ThumbprintList` when its CA is not in the system trust store. Restrict IAM egress to that IdP and deny metadata addresses. |
| An HTTP loopback OIDC provider is rejected because HTTPS is required, or because its explicit port/private address is invalid. | HTTP requires `--oidc-allow-insecure-transport`; loopback/private addresses and explicit ports separately require `--oidc-allow-private-endpoints`. | For a provider bound to loopback in the IAM pod, enable both flags. Do not enable insecure transport across a routable network: it disables hostname, CA-chain, and thumbprint verification. |
| OIDC succeeds only with `--oidc-allow-insecure-transport`. | The IdP certificate, hostname, or registered thumbprint is wrong or untrusted. The flag bypasses all three checks rather than fixing them. | Remove the insecure flag and correct the certificate SAN/chain or registered thumbprint. Reserve insecure transport for an independently trusted loopback-sidecar path. |

---

## WebUI Login Issues

### uBlock Origin or other ad blockers may block WebUI login

Ad blockers (such as uBlock Origin) can interfere with WebUI login requests, causing failures that appear in the browser console as CORS errors. See [#1874](https://github.com/versity/versitygw/issues/1874).

Disable the ad blocker for the WebUI origin, or add an exception rule, to resolve this.

---

## Common Client Configuration Issues

See [S3 Client Configuration](./S3-Client-Configuration) for detailed guidance on configuring specific S3 clients to work with versitygw.

- **Path style addressing**: most clients default to virtual host style. versitygw uses path style by default. Configure the client to use path style requests, or enable virtual host style with `--virtual-domain`.
- **TLS certificate errors**: if using a self-signed certificate, configure the client to trust it or disable TLS verification (for testing only). See [TLS](./TLS).
- **HTTP vs HTTPS**: ensure the client endpoint scheme matches whether TLS is enabled on the gateway.