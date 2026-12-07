These options apply to the gateway independently of its storage backend.
When available, a short option can be used in place of the long option.
Environment variables are shown in brackets in each usage block and have
the same effect as the corresponding command-line option. Set boolean
environment variables to `true`, for example `VGW_QUIET=true`.

## Contents

- [Version information](#version-information)
- [Core gateway configuration](#core-gateway-configuration)
- [WebUI and static website endpoints](#webui-and-static-website-endpoints)
- [TLS and admin listeners](#tls-and-admin-listeners)
- [Addressing and access behavior](#addressing-and-access-behavior)
- [Request and audit logging](#request-and-audit-logging)
- [Socket permissions and health checks](#socket-permissions-and-health-checks)
- [Event notifications](#event-notifications)
- [IAM backends](#iam-backends)
  - [Standalone IAM service backend](#standalone-iam-service-backend)
  - [Internal file backend](#internal-file-backend)
  - [LDAP backend](#ldap-backend)
  - [HashiCorp Vault backend](#hashicorp-vault-backend)
  - [S3-backed IAM](#s3-backed-iam)
  - [Azure Blob-backed IAM](#azure-blob-backed-iam)
  - [FreeIPA backend](#freeipa-backend)
  - [IAM cache and debugging](#iam-cache-and-debugging)
- [S3 behavior and limits](#s3-behavior-and-limits)
- [Metrics](#metrics)
- [Debugging, profiling, and connections](#debugging-profiling-and-connections)
- [Command placement and standalone IAM](#command-placement-and-standalone-iam)

## Version information

```
   --version, -v           list versitygw version (default: false)
```
The version option will print the current binary version and exit. For example:
```bash
$ ./versitygw --version
Version  : v0.1
Build    : a881893
BuildTime: 2023-05-29_05:16:34AM
```

## Core gateway configuration

```
   --port value, -p value  gateway listen address: <ip>:<port>, :<port>, /path/to/socket for file-backed UNIX sockets, or @name for Linux abstract namespace sockets (can be specified multiple times for listening on multiple addresses) (default: ":7070") [$VGW_PORT]
```
The port option specifies the listening address for the S3 server. It accepts TCP addresses in the form `<ip>:<port>` (listen on a specific network interface) or `:<port>` (listen on all interfaces). The `<ip>` can be IP dotted notation or a resolvable hostname; the `<port>` can be a numeric port or a service name from `/etc/services`. UNIX socket paths are also supported (e.g. `/run/vgw/s3.sock` for a file-backed socket, or `@vgw-s3` for a Linux abstract namespace socket). The option can be specified multiple times to listen on multiple addresses simultaneously.

This option determines the S3 client endpoint to use. For example `--port 192.168.0.1:6000` would require the S3 client to configure a server endpoint such as `http://192.168.0.1:6000`.
***
```
   --access value, -a value  root user access key [$ROOT_ACCESS_KEY_ID, $ROOT_ACCESS_KEY]
   --secret value, -s value  root user secret access key [$ROOT_SECRET_ACCESS_KEY, $ROOT_SECRET_KEY]
   --region value, -r value  s3 region string (default: "us-east-1") [$VGW_REGION]
```
The `access` and `secret` options will specify the root account credentials. The root account is granted full authorization to all API requests after authentication. This is generally useful for creating user level buckets and assigning ACL grants. The `access` and `secret` options can be specified through environment variables (access: ROOT_ACCESS_KEY_ID or ROOT_ACCESS_KEY) (secret: ROOT_SECRET_ACCESS_KEY or ROOT_SECRET_KEY) or with the command line options. The environment variables can help to hide the credentials from process listings. The region is an optional argument, and will default to `us-east-1` if not specified.

The same `--access` and `--secret` options supply the root credentials for the standalone IAM service when running the `versitygw iam` command, where both are required. See [Standalone-IAM-Setup](./Standalone-IAM-Setup) for details.
***
```
   --max-connections value, --mc value     maximum number of concurrent connections s3 api server may serve (default: 250000) [$VGW_MAX_CONNECTIONS]
   --max-requests value, --mr value        maximum number of in-flight requests s3 api server may serve (default: 100000) [$VGW_MAX_REQUESTS]
```
The `--max-connections` option limits the total number of concurrent TCP connections the S3 API server will accept. The `--max-requests` option limits the number of requests actively being processed at any given time. These limits help protect the gateway from being overwhelmed under heavy load. Requests that exceed the max-requests limit will receive a 503 response. Both values must be positive. Setting `--max-requests` higher than `--max-connections` is accepted but prints a warning because connections can be exhausted before request throttling takes effect. The defaults are 250,000 concurrent connections and 100,000 in-flight requests.

## WebUI and static website endpoints

```
   --webui value                           enable WebUI server on the specified listen address (e.g. ':7071', '127.0.0.1:7071', 'localhost:7071', '/run/vgw/webui.sock'; supports the same UNIX socket forms as --port; can be specified multiple times for listening on multiple addresses; disabled when omitted) [$VGW_WEBUI_PORT]
   --webui-cert value                      TLS cert file for WebUI (defaults to --cert value when WebUI is enabled) [$VGW_WEBUI_CERT]
   --webui-key value                       TLS key file for WebUI (defaults to --key value when WebUI is enabled) [$VGW_WEBUI_KEY]
   --webui-no-tls                          disable TLS for WebUI even if TLS is configured for the gateway (default: false) [$VGW_WEBUI_NO_TLS]
```
The `--webui` option specifies the listening address for a server that hosts the web-based GUI. The WebUI is only enabled when this option is specified. It supports the same address forms as `--port` (TCP addresses, UNIX socket paths, and Linux abstract namespace sockets) and can be specified multiple times to listen on multiple addresses. The WebUI provides a browser-based interface for managing and monitoring the gateway. More details on configuring and using the WebGUI can be found at [WebGUI](./WebGUI).

The `--webui-cert` and `--webui-key` options specify separate TLS certificate files for the WebUI server. If not specified but WebUI is enabled, these will default to the values of `--cert` and `--key` respectively. The `--webui-no-tls` option allows you to disable TLS for the WebUI even when TLS is configured for the main S3 gateway.
***
```
   --webui-gateways value [ --webui-gateways value ]             override auto-detected S3 gateway URLs for WebUI (e.g. 'http://localhost:7070', 'https://s3.example.com'; can be specified multiple times) [$VGW_WEBUI_GATEWAYS]
   --webui-admin-gateways value [ --webui-admin-gateways value ] override auto-detected admin gateway URLs for WebUI (e.g. 'http://localhost:7080', 'https://admin.example.com'; can be specified multiple times) [$VGW_WEBUI_ADMIN_GATEWAYS]
   --webui-iam-gateways value [ --webui-iam-gateways value ]     standalone IAM service URLs offered to the WebUI login page (e.g. 'http://localhost:7076', 'https://iam.example.com'; can be specified multiple times). Not auto-detected from an S3 gateway: the IAM service is a separate process. Setting this also tells the WebUI that the standalone IAM service, not the admin API, manages this deployment: the admin endpoint is ignored entirely (hidden from the login page along with every admin-API surface), and the management pages run on the S3 and IAM APIs alone [$VGW_WEBUI_IAM_GATEWAYS]
```
By default, the WebUI auto-detects the S3 and admin gateway URLs from the gateway's listen address configuration. The `--webui-gateways` option overrides the auto-detected S3 gateway URLs presented to the WebUI, useful when the gateway is behind a reverse proxy or load balancer and the publicly accessible URL differs from the local listen address. Similarly, `--webui-admin-gateways` overrides the auto-detected admin gateway URLs. Both options can be specified multiple times to provide multiple gateway endpoints.

The `--webui-iam-gateways` URLs are never auto-detected because the IAM service is a separate process, and setting the option switches the WebUI into standalone IAM mode, hiding the admin endpoint and every admin-API surface. A browser served from a different origin than the IAM service also needs `--cors-allow-origin` set on the `versitygw iam` process. See [WebGUI](./WebGUI) and [Standalone-IAM-Setup](./Standalone-IAM-Setup).
***
```
   --webui-path-prefix value               mount the WebUI under a path prefix (e.g. '/ui'); must be single segment path that starts with '/' [$VGW_WEBUI_PATH_PREFIX]
   --webui-s3-prefix value                 mount the WebUI on the S3 port at the given path prefix (e.g. '/ui'); must start with '/', must not be '/', and must not end with '/' [$VGW_WEBUI_S3_PREFIX]
```
The `--webui-path-prefix` option mounts the WebUI under a specified path prefix on the dedicated WebUI port, useful when the WebUI is served behind a reverse proxy that expects a path prefix. The `--webui-s3-prefix` option also mounts the WebUI directly on every S3 listener and does not require a separate `--webui` listener; both listener forms may be enabled together. WebUI routes are registered before S3 routes, so a prefix such as `/ui` masks an S3 bucket named `ui`.
***
```
   --webui-oidc-issuer value                enable WebUI OIDC single sign-on [$VGW_WEBUI_OIDC_ISSUER]
   --webui-oidc-client-id value             public OIDC client ID [$VGW_WEBUI_OIDC_CLIENT_ID]
   --webui-oidc-role-arn value              default role assumed by WebUI SSO [$VGW_WEBUI_OIDC_ROLE_ARN]
   --webui-oidc-role-claim value            ID-token claim containing role ARN(s) [$VGW_WEBUI_OIDC_ROLE_CLAIM]
   --webui-oidc-scopes value                OIDC scopes including openid (default: "openid profile email") [$VGW_WEBUI_OIDC_SCOPES]
   --webui-oidc-label value                 SSO sign-in button label (default: "Sign in with SSO") [$VGW_WEBUI_OIDC_LABEL]
   --webui-oidc-session-duration value      requested SSO session lifetime in seconds [$VGW_WEBUI_OIDC_SESSION_DURATION]
   --webui-oidc-redirect-uri value           OIDC redirect URI [$VGW_WEBUI_OIDC_REDIRECT_URI]
   --webui-oidc-allow-http                  allow an HTTP OIDC issuer for testing (default: false) [$VGW_WEBUI_OIDC_ALLOW_HTTP]
```
These options configure WebUI single sign-on and are sent to the browser;
they must not contain secrets. `--webui-oidc-issuer` requires
`--webui-iam-gateways` and a matching OIDC provider and role in standalone
IAM. Supply at least one of `--webui-oidc-role-arn` or
`--webui-oidc-role-claim`. The redirect URI must be on the WebUI's origin;
scopes must include `openid`. The session duration is 900–43200 seconds,
subject to the role's maximum; `0` uses the IAM service's 3600-second
default. `--webui-oidc-allow-http` is for testing only, and the IAM service
must separately allow the same HTTP issuer. See [WebGUI SSO](./WebGUI#single-sign-on-sso)
for configuration details.
***
```
   --website value                         enable static website hosting endpoint on the specified listen address (e.g. ':8080'; same forms as --port; can be specified multiple times; requires --website-domain) [$VGW_WEBSITE_PORT]
   --website-domain value                  base domain for website virtual-host routing (e.g. 'example.com'); host 'blog.example.com' serves bucket 'blog', host 'example.com' serves bucket 'example.com'; when omitted the full hostname is used as the bucket name (catch-all mode, buckets named as FQDNs) [$VGW_WEBSITE_DOMAIN]
   --website-cert value                    TLS cert file for website endpoint (defaults to --cert value when website is enabled) [$VGW_WEBSITE_CERT]
   --website-key value                     TLS key file for website endpoint (defaults to --key value when website is enabled) [$VGW_WEBSITE_KEY]
   --website-no-tls                        disable TLS for website endpoint even if TLS is configured for the gateway (default: false) [$VGW_WEBSITE_NO_TLS]
```
The `--website` option enables a static website hosting endpoint on one or more listen addresses using the same address forms as `--port` (TCP addresses, UNIX socket paths, and Linux abstract namespace sockets). This endpoint serves bucket website content and is disabled unless `--website` is specified.

The `--website-domain` option controls virtual-host bucket mapping for the website endpoint. With `--website-domain example.com`, requests for `blog.example.com` serve bucket `blog`, and requests for `example.com` serve bucket `example.com`. If `--website-domain` is omitted, the full request hostname is used as the bucket name (catch-all mode for FQDN-named buckets). The `--website` usage text describes `--website-domain` as required, but the gateway does not enforce it at startup: with `--website` set and `--website-domain` empty the website endpoint starts in catch-all mode and prints `initializing website endpoint (catch-all)`.

The `--website-cert` and `--website-key` options configure TLS specifically for the website endpoint. When website hosting is enabled and these are not set, they default to `--cert` and `--key`. Use `--website-no-tls` to force plaintext HTTP on the website endpoint even if TLS is configured for the main gateway.

See [Static Website Hosting](./Static-Website-Hosting) for DNS and TLS setup,
public-read policy requirements, website configuration examples, redirects,
error documents, and CORS behavior.
***
```
   --cors-allow-origin value               default CORS Access-Control-Allow-Origin value (applied when no bucket CORS configuration exists, for admin APIs, and for the standalone IAM API); required on the 'iam' command before a browser-based WebUI on another origin can reach it [$VGW_CORS_ALLOW_ORIGIN]
```
The `cors-allow-origin` option sets a default CORS (Cross-Origin Resource Sharing) Access-Control-Allow-Origin header value. This is applied when no bucket-specific CORS configuration exists, and is also used for admin API responses. This is useful for allowing web applications from specific domains to access the gateway.

This option applies to the `versitygw iam` command as well, where it governs the public IAM API: a browser-based WebUI on a different origin than the standalone IAM service cannot reach it until the `iam` process is given a matching value. Starting `iam` with `--webui` but no `--cors-allow-origin` defaults the value to `*` and warns on stderr (see [WebGUI](./WebGUI)). Requests that carry no `Origin` header are never touched by the CORS middleware, so command line and SDK clients are unaffected.

## TLS and admin listeners

```
   --cert value            TLS cert file [$VGW_CERT]
   --key value             TLS key file [$VGW_KEY]
```
The `cert` and `key` values are optional. When not specified, the server will not use TLS. To enable TLS connections, both `cert` and `key` must be provided. The value for these options are the filenames for the respective options. The files must contain PEM encoded data. The certificate file may contain intermediate certificates following the leaf certificate to form a certificate chain.
***
```
   --admin-port value, --ap value          gateway admin server listen address: <ip>:<port>, :<port>, /path/to/socket for file-backed UNIX sockets, or @name for Linux abstract namespace sockets (can be specified multiple times for listening on multiple addresses) [$VGW_ADMIN_PORT]
   --admin-cert value                      TLS cert file for admin server [$VGW_ADMIN_CERT]
   --admin-cert-key value                  TLS key file for admin server [$VGW_ADMIN_CERT_KEY]
   --admin-path-prefix value               mount the admin API under a path prefix (e.g. '/admin'), on --admin-port or, when that is unset, on the S3 port; must be '/' followed by a single segment of letters, digits, '-', '.', '_' or '~' [$VGW_ADMIN_PATH_PREFIX]
```
The admin server endpoint can optionally be set to listen on a different interface, port, or UNIX socket than the S3 service. This allows for better control of firewall restrictions to the admin endpoint. The option supports the same address forms as `--port` and can be specified multiple times to listen on multiple addresses.

When `--admin-port` is omitted, admin routes share the S3 listeners and use the S3 `--cert` and `--key`. When `--admin-port` is set, it creates an independent server: `--admin-cert` and `--admin-cert-key` do **not** inherit the S3 certificate. If the admin certificate pair is omitted, that dedicated listener serves plaintext HTTP and must be protected by network policy or a TLS-terminating proxy. Both admin certificate options must be provided together.

The `--admin-path-prefix` option mounts all admin API routes below the given prefix. It applies to the dedicated `--admin-port` listener or, when that option is omitted, to the shared S3 listener; leave it empty to serve admin routes from the root path. The prefix must be exactly one non-empty path segment beginning with `/`, such as `/admin`; `/api/admin`, `/admin/`, `/.`, and `/..` are rejected. When the admin API shares the S3 listener, its prefix must differ from `--webui-s3-prefix` so that WebUI routing does not shadow the admin routes. Auto-detected WebUI admin gateway URLs include the configured prefix.
***
```
   --admin-max-connections value, --amc value  maximum number of concurrent connections s3 admin server may handle (default: 250000) [$VGW_ADMIN_MAX_CONNECTIONS]
   --admin-max-requests value, --amr value     maximum number of in-flight requests s3 admin server may handle (default: 100000) [$VGW_ADMIN_MAX_REQUESTS]
```
These options apply the same connection and in-flight request limits as `--max-connections` and `--max-requests`, but only when `--admin-port` creates a separate admin server. When admin routes share the S3 listeners, the main S3 limits apply and the admin-specific values are unused. Both values must be positive for a dedicated admin server. A max-request value above max-connections is accepted with the same exhaustion warning as the S3 listener.

## Addressing and access behavior

```
   --virtual-domain value, --vd value      enables the virtual host style bucket addressing with the specified arg as the base domain [$VGW_VIRTUAL_DOMAIN]
```
The virtual domain option enables the virtual host style bucket addressing. The path style addressing is the default, and remains enabled even when virtual host style is enabled. The virtual domain option specifies the domain name that will be used for the virtual host style addressing. For virtual addressing, access to a bucket is in the request form:
```
https://<bucket>.<VGW_VIRTUAL_DOMAIN>/
```
for example: `https://mybucket.example.com/` where virtual domain option is set to `example.com` and all subdomains of the virtual domain should be reserved for buckets. This means that virtual host addressing will generally require a DNS entry for each bucket that needs to be accessed. The default path style request is of the form:
```
https://<VGW_ENDPOINT>/<bucket>
```
***
```
   --disable-acl, --noacl  disables gateway ACLs, by ignoring all ACL headers (default: false) [$VGW_DISABLE_ACL]
```
The `--disable-acl` option disables all bucket ACL (Access Control List) processing in the gateway. When set, all ACL-related request headers are ignored and no ACL enforcement is performed. This option is useful for backends that do not support storing ACL metadata.

### Region handling

By default, SigV4 requests must use `--region` (`VGW_REGION`, default
`us-east-1`), except that `ListBuckets` also accepts `us-east-1`. Set
`--allow-any-region` (`VGW_ALLOW_ANY_REGION`, off by default) to accept
header signatures, presigned URLs and POST signatures for any region on
S3 and admin endpoints. Signatures are still verified using the client's
signing region. `CreateBucket` can then use any `LocationConstraint` or
omit it. The gateway still reports its configured region and uses it for
the `ListBuckets` `bucket-region` filter. IAM and STS still sign in `us-east-1`.

### Bucket listing scope

`--list-buckets-scope` (`VGW_LIST_BUCKETS_SCOPE`) controls what `ListBuckets`
returns to non-admin callers using a gateway IAM backend without identity
policies:

| Value | Returned buckets |
|---|---|
| `owned` (default) | Only buckets owned by the caller |
| `accessible` | Owned buckets and buckets whose ACL or policy grants the caller `s3:ListBucket` on at least part of the bucket; public grants alone do not count |
| `all` | Every bucket, without granting access to its contents |

`accessible` reads the policy of each unowned bucket on every listing.
With standalone IAM, only `owned` is accepted; [standalone IAM listing
rules](./Standalone-IAM#bucket-listing) determine the result.
The [S3 proxy without a metadata bucket](./S3-Backend#behaviour-when-not-configured)
returns upstream results without ownership or access filtering after the
caller is authorized to list buckets.

## Request and audit logging

```
   --quiet, -q                             silence stdout request logging output (default: false) [$VGW_QUIET]
```
The quiet option silences the request summary written to stdout by default. It does not disable `--access-log`, `--admin-access-log`, debug output selected by `--log-level`, startup messages, warnings, or errors.
***
```
   --access-log value                      enable server access logging to specified file, stdout, stderr, or - for stdout [$LOGFILE, $VGW_ACCESS_LOG]
```
The access-log value is optional. A path appends S3 access records to that file; `stdout` and `-` write to standard output, and `stderr` writes to standard error. Stream names are case-insensitive. Use absolute file paths because some backends can change the process working directory. `VGW_ACCESS_LOG` is the preferred environment variable; the legacy `LOGFILE` variable is shared with the admin logger and can unintentionally configure both. This option is mutually exclusive with `--log-webhook-url`. See [S3 and Admin Access Logging](./S3-server-access-log) for formats, container configuration, and rotation.
***
```
   --admin-access-log value                enable admin server access logging to specified file, stdout, stderr, or - for stdout [$LOGFILE, $VGW_ADMIN_ACCESS_LOG]
```
The admin-access-log option records admin API requests whether those routes share the S3 listener or use a dedicated `--admin-port`. It accepts the same file and stream destinations as `--access-log`, but uses a shorter admin-specific field layout. `VGW_ADMIN_ACCESS_LOG` is preferred over the shared legacy `LOGFILE` variable. Admin logging is independent of S3 file or webhook logging.
***
```
   --log-webhook-url value                 webhook url to send the audit logs [$WEBHOOK, $VGW_LOG_WEBHOOK_URL]
```
The log-webhook-url is optional. When defined, the server sends S3 access log entries to the provided webhook URL formatted as JSON. This option can also be set through the `WEBHOOK` or `VGW_LOG_WEBHOOK_URL` environment variables. It is mutually exclusive with `--access-log`; `--admin-access-log` can still be enabled because the webhook does not carry admin records. See [Webhook](./Webhook-log-entries) for more details and log format.

Set `--client-ip-header` (`VGW_CLIENT_IP_HEADER`) to `X-Forwarded-For`
or `X-Real-Ip` to log the original client address behind a proxy. This
requires `--trusted-proxies` (`VGW_TRUSTED_PROXIES`), a comma-separated
list of proxy IP addresses, CIDRs, or `unix` for Unix-socket peers.
Headers from untrusted peers are ignored. For `X-Forwarded-For` the
gateway walks the chain from right to left, skipping trusted hops.
It uses the first untrusted hop, or the leftmost address if all hops
are trusted. Unusable header values fall back to the socket peer.
This affects logging, not the peer address used by `aws:SourceIp`
conditions. Configure only proxies you operate and trust.

## Socket permissions and health checks

```
   --socket-perm value                     file permissions for file-backed UNIX domain sockets (octal, e.g. '0660'); ignored for TCP/IP and abstract namespace sockets [$VGW_SOCKET_PERM]
```
The `--socket-perm` option sets the file mode used when the gateway creates file-backed UNIX domain sockets for `--port`, `--admin-port`, `--webui`, or `--website`. The value must be an octal permission string such as `0660`. This option has no effect for TCP listeners or Linux abstract namespace sockets.
***
```
   --health value                          health check endpoint path. Health endpoint will be configured on GET http method: GET <health>
                                                   NOTICE: the path has to be specified with '/'. e.g /health [$VGW_HEALTH]
```
The health option specifies a health check endpoint often used for load balancers to verify the gateway is alive. The health endpoint masks any bucket with this setting. For example, if the health endpoint is set to `/health`, the gateway will not allow creating or listing contents of a bucket called `health`. The health endpoint is unauthenticated, and returns a 200 status for GET.

## Event notifications

```
   --event-kafka-url value, --eku value    kafka server url to send the bucket notifications. [$VGW_EVENT_KAFKA_URL]
   --event-kafka-topic value, --ekt value  kafka server pub-sub topic to send the bucket notifications to [$VGW_EVENT_KAFKA_TOPIC]
   --event-kafka-key value, --ekk value    kafka server put-sub topic key to send the bucket notifications to [$VGW_EVENT_KAFKA_KEY]
```
Bucket events can be sent to a kafka message bus. When event-kafka-url, event-kafka-topic, and optionally event-kafka-key are specified, all configured bucket events will be sent to the kafka service. See [Events-Notifications](./Events-Notifications) for more details and format.
***
```
   --event-nats-url value, --enu value     nats server url to send the bucket notifications [$VGW_EVENT_NATS_URL]
   --event-nats-topic value, --ent value   nats server pub-sub topic to send the bucket notifications to [$VGW_EVENT_NATS_TOPIC]
```
Bucket events can be sent to a NATS messaging service. When event-nats-url and event-nats-topic are specified, all configured bucket events will be sent to the NATS messaging service. See [Events-Notifications](./Events-Notifications) for more details and format.
***
```
   --event-rabbitmq-url value, --eru value                 rabbitmq server url to send the bucket notifications (amqp or amqps scheme) [$VGW_EVENT_RABBITMQ_URL]
   --event-rabbitmq-exchange value, --ere value            rabbitmq exchange to publish bucket notifications to (blank for default) [$VGW_EVENT_RABBITMQ_EXCHANGE]
   --event-rabbitmq-routing-key value, --errk value        rabbitmq routing key when publishing bucket notifications (defaults to bucket name when blank) [$VGW_EVENT_RABBITMQ_ROUTING_KEY]
```
Bucket events can be sent to a RabbitMQ messaging service. When event-rabbitmq-url is specified, all configured bucket events will be sent to the RabbitMQ service. The exchange and routing key are optional parameters that allow for more granular message routing. If the routing key is not specified, it defaults to the bucket name. See [Events-Notifications](./Events-Notifications) for more details and format.
***
```
   --event-webhook-url value, --ewu value          webhook url to send bucket notifications [$VGW_EVENT_WEBHOOK_URL]
```
Bucket events can be sent to a webhook URL. When event-webhook-url is specified, all configured bucket events will be sent to the configured webhook endpoint. See [Events-Notifications](./Events-Notifications) for more details and format.
***
```
   --event-filter value, --ef value                bucket event notifications filters configuration file path [$VGW_EVENT_FILTER]
```
Bucket events can be filtered using the notifications filters configuration file to only send configured events to the enabled event service. This is used in conjunction with one of the service event options. See [Events-Notifications](./Events-Notifications) for more details and format.

## IAM backends

The gateway can authenticate through one IAM backend. Setting the backend's
activation option selects it; if options for multiple backends are present,
the first configured backend in the following precedence order wins:

| Precedence | Backend | Activation option | Related options |
|---:|---|---|---|
| 1 | Standalone IAM service | `--iam-standalone-endpoint` | `--iam-standalone-*`, `--iam-cache-disable`, and `--iam-cache-ttl` |
| 2 | Internal file store | `--iam-dir` | Common `--iam-cache-*` options |
| 3 | LDAP | `--iam-ldap-url` | `--iam-ldap-*`, common cache options, and `--iam-debug` |
| 4 | S3-backed IAM | `--s3-iam-endpoint` | `--s3-iam-*`, common cache options, and `--iam-debug` |
| 5 | Azure Blob-backed IAM | `--iam-azure-container` | `--iam-azure-*` and common cache options |
| 6 | HashiCorp Vault | `--iam-vault-endpoint-url` | `--iam-vault-*` and common cache options |
| 7 | FreeIPA | `--ipa-host` | `--ipa-*` and common cache options |

When none of these activation options is set, the gateway runs in
single-account mode and accepts only the root credentials configured by
`--access` and `--secret`.

The S3 gateway caches IAM lookups by default. Standalone IAM uses separate
caches for derived signing keys and identity-policy decisions; see
[IAM cache and debugging](#iam-cache-and-debugging).

### Standalone IAM service backend

***
```
   --iam-standalone-endpoint value            standalone IAM service private-endpoint address: a unix socket path, or <host>:<port> when mTLS (--iam-standalone-client-cert/-key/--iam-standalone-server-ca) is also configured [$VGW_IAM_STANDALONE_ENDPOINT]
   --iam-standalone-access value              access key this gateway signs its own calls to the standalone IAM service with (must be set together with --iam-standalone-secret; both default to --access/--secret root) [$VGW_IAM_STANDALONE_ACCESS]
   --iam-standalone-secret value              secret key this gateway signs its own calls to the standalone IAM service with (must be set together with --iam-standalone-access; both default to --access/--secret root) [$VGW_IAM_STANDALONE_SECRET]
   --iam-standalone-client-cert value         client TLS certificate this gateway presents to the standalone IAM service (required for a non-unix-socket --iam-standalone-endpoint) [$VGW_IAM_STANDALONE_CLIENT_CERT]
   --iam-standalone-client-cert-key value     private key for --iam-standalone-client-cert [$VGW_IAM_STANDALONE_CLIENT_CERT_KEY]
   --iam-standalone-server-ca value           PEM-encoded CA bundle used to verify the standalone IAM service's server certificate (required for a non-unix-socket --iam-standalone-endpoint) [$VGW_IAM_STANDALONE_SERVER_CA]
   --iam-standalone-default-uid value         POSIX uid assigned to every account resolved through the standalone IAM backend (it has no per-user POSIX identity of its own) (default: 0) [$VGW_IAM_STANDALONE_DEFAULT_UID]
   --iam-standalone-default-gid value         POSIX gid assigned to every account resolved through the standalone IAM backend (default: 0) [$VGW_IAM_STANDALONE_DEFAULT_GID]
   --iam-standalone-default-project-id value  project id assigned to every account resolved through the standalone IAM backend (default: 0) [$VGW_IAM_STANDALONE_DEFAULT_PROJECT_ID]
```
These options connect the S3 gateway to a standalone IAM service, the separate `versitygw iam` process described in [Standalone-IAM](./Standalone-IAM). Setting `--iam-standalone-endpoint` selects that backend and takes precedence over every other IAM option on this page. `--iam-standalone-access` and `--iam-standalone-secret` must be set together or both left empty, in which case the gateway signs its calls to the IAM service with the root credentials from `--access`/`--secret`. The three `--iam-standalone-default-*` values are process-wide and apply to every account resolved through this backend, because the IAM service carries no per-user POSIX identity. Setup, certificate generation and the matching options on the service side are in [Standalone-IAM-Setup](./Standalone-IAM-Setup).

### Internal file backend

***
```
   --iam-dir value                         if defined, run internal iam service within this directory [$VGW_IAM_DIR]
```
The iam-dir option will enable the internal IAM service with accounts stored in a file under the specified directory. This is provided to minimize dependencies on outside services for basic functionality. The local account files are plain text and only protected with file permissions. This IAM service is added for convenience, but is not considered as secure or scalable as a dedicated IAM service. See [Multi-Tenant](./Multi-Tenant#iam-internal) for more details. This internal backend is unrelated to the standalone IAM service selected by `--iam-standalone-endpoint`. The `VGW_IAM_DIR` environment variable is shared with the `--dir` option of the `versitygw iam` command, but the two on-disk formats are different and incompatible.

### LDAP backend

***
```
   --iam-ldap-url value                    ldap server url to store iam data [$VGW_IAM_LDAP_URL]
   --iam-ldap-bind-dn value                ldap server binding dn, example: 'cn=admin,dc=example,dc=com' [$VGW_IAM_LDAP_BIND_DN]
   --iam-ldap-bind-pass value              ldap server user password [$VGW_IAM_LDAP_BIND_PASS]
   --iam-ldap-query-base value             ldap server destination query, example: 'ou=iam,dc=example,dc=com' [$VGW_IAM_LDAP_QUERY_BASE]
   --iam-ldap-object-classes value         ldap server object classes used to store the data. provide it as comma separated string, example: 'top,person' [$VGW_IAM_LDAP_OBJECT_CLASSES]
   --iam-ldap-access-atr value             ldap server user access key id attribute name [$VGW_IAM_LDAP_ACCESS_ATR]
   --iam-ldap-secret-atr value             ldap server user secret access key attribute name [$VGW_IAM_LDAP_SECRET_ATR]
   --iam-ldap-role-atr value               ldap server user role attribute name [$VGW_IAM_LDAP_ROLE_ATR]
   --iam-ldap-user-id-atr value            ldap server user id attribute name [$VGW_IAM_LDAP_USER_ID_ATR]
   --iam-ldap-group-id-atr value           ldap server user group id attribute name [$VGW_IAM_LDAP_GROUP_ID_ATR]
   --iam-ldap-project-id-atr value         ldap server user project id attribute name [$VGW_IAM_LDAP_PROJECT_ID_ATR]
   --iam-ldap-tls-skip-verify              disable TLS certificate verification for LDAP connections (insecure, for self-signed certificates) (default: false) [$VGW_IAM_LDAP_TLS_SKIP_VERIFY]
```
The ldap options will enable the LDAP IAM service with accounts stored in an external LDAP service. The iam-ldap-access-atr, iam-ldap-secret-atr, and iam-ldap-role-atr define the LDAP attributes that map to access, secret credentials and role respectively. The iam-ldap-tls-skip-verify option disables TLS certificate verification, which is useful for development environments with self-signed certificates but should not be used in production. See [Multi-Tenant](./Multi-Tenant#iam-ldap) for more details.

### HashiCorp Vault backend

***
```
   --iam-vault-endpoint-url value                  vault server url [$VGW_IAM_VAULT_ENDPOINT_URL]
   --iam-vault-namespace value                     vault server namespace [$VGW_IAM_VAULT_NAMESPACE]
   --iam-vault-secret-storage-path value           vault server secret storage path [$VGW_IAM_VAULT_SECRET_STORAGE_PATH]
   --iam-vault-secret-storage-namespace value      vault server secret storage namespace [$VGW_IAM_VAULT_SECRET_STORAGE_NAMESPACE]
   --iam-vault-auth-method value                   vault server auth method [$VGW_IAM_VAULT_AUTH_METHOD]
   --iam-vault-auth-namespace value                vault server auth namespace [$VGW_IAM_VAULT_AUTH_NAMESPACE]
   --iam-vault-mount-path value                    vault server mount path [$VGW_IAM_VAULT_MOUNT_PATH]
   --iam-vault-root-token value                    vault server root token [$VGW_IAM_VAULT_ROOT_TOKEN]
   --iam-vault-role-id value                       vault server user role id [$VGW_IAM_VAULT_ROLE_ID]
   --iam-vault-role-secret value                   vault server user role secret [$VGW_IAM_VAULT_ROLE_SECRET]
   --iam-vault-server_cert value                   vault server TLS certificate [$VGW_IAM_VAULT_SERVER_CERT]
   --iam-vault-client_cert value                   vault client TLS certificate [$VGW_IAM_VAULT_CLIENT_CERT]
   --iam-vault-client_cert_key value               vault client TLS certificate key [$VGW_IAM_VAULT_CLIENT_CERT_KEY]
```
The Vault IAM options enable the HashiCorp Vault IAM service with accounts stored in a Vault server. This service stores IAM credentials in the kv-v2 engine and supports root token authentication (not recommended for production) and role-based authentication. The gateway uses the access key as the key and stores the JSON serialized account data as the value. This IAM service is intended to be managed through the versitygw admin commands similar to the internal IAM service. See [IAM-Vault](./IAM-Vault) for more details and configuration examples. The standalone IAM service has its own `--vault-*` options that share these `VGW_IAM_VAULT_*` environment variables, so one environment file configures both.

### S3-backed IAM

***
```
   --s3-iam-access value                   s3 IAM access key [$VGW_S3_IAM_ACCESS_KEY]
   --s3-iam-secret value                   s3 IAM secret key [$VGW_S3_IAM_SECRET_KEY]
   --s3-iam-region value                   s3 IAM region (default: "us-east-1") [$VGW_S3_IAM_REGION]
   --s3-iam-bucket value                   s3 IAM bucket [$VGW_S3_IAM_BUCKET]
   --s3-iam-endpoint value                 s3 IAM endpoint [$VGW_S3_IAM_ENDPOINT]
   --s3-iam-noverify                       s3 IAM disable ssl verification (default: false) [$VGW_S3_IAM_NO_VERIFY]
```
The S3 IAM service is similar to the internal IAM service, but instead stores the account information JSON encoded in an S3 object. This should use a bucket that is not accessible to general users when using s3 backend to prevent access to account credentials. This IAM service is added for convenience, but is not considered as secure or scalable as a dedicated IAM service. See [Multi-Tenant](./Multi-Tenant#iam-s3) for more details.

### Azure Blob-backed IAM

Azure Blob-backed IAM stores gateway account records in a dedicated Azure
container. Create the container before starting the gateway and grant it
read and write access. This IAM backend can be used with any object storage
backend and does not provide the standalone IAM Query API or identity policies.

| Flag | Environment variable | Purpose |
|---|---|---|
| `--iam-azure-container` | `VGW_IAM_AZURE_CONTAINER` | Container name; enables this backend |
| `--iam-azure-account` | `VGW_IAM_AZURE_ACCOUNT_NAME` | Storage account name |
| `--iam-azure-access-key` | `VGW_IAM_AZURE_ACCESS_KEY` | Storage account key |
| `--iam-azure-sas-token` | `VGW_IAM_AZURE_SAS_TOKEN` | SAS token as an alternative to the account key |
| `--iam-azure-url` | `VGW_IAM_AZURE_ENDPOINT` | Custom Azure Blob service endpoint; defaults to `https://<account>.blob.core.windows.net/` |

### FreeIPA backend

***
```
   --ipa-host value                                FreeIPA server url e.g. https://ipa.example.test [$VGW_IPA_HOST]
   --ipa-vault-name value                          A name of the user vault containing their secret [$VGW_IPA_VAULT_NAME]
   --ipa-user value                                Username used to connect to FreeIPA (requires permissions to read user vault contents) [$VGW_IPA_USER]
   --ipa-password value                            Password of the user used to connect to FreeIPA [$VGW_IPA_PASSWORD]
   --ipa-insecure                                  Disable verify TLS certificate of FreeIPA server (default: false) [$VGW_IPA_INSECURE]
```
The ipa options will enable the [FreeIPA](https://www.freeipa.org) IAM service. This service does not allow user management through `versitygw admin` commands, and instead requires accounts be directly managed in the FreeIPA server. See [Multi-Tenant](./Multi-Tenant#iam-freeipa) for more details.

### IAM cache and debugging

***
```
   --iam-cache-disable                     disable local iam cache (default: false) [$VGW_IAM_CACHE_DISABLE]
   --iam-cache-ttl value                   local iam cache entry ttl (seconds) (default: 120) [$VGW_IAM_CACHE_TTL]
   --iam-cache-prune value                 local iam cache cleanup interval (seconds) (default: 3600) [$VGW_IAM_CACHE_PRUNE]
   --iam-standalone-policy-cache-ttl value identity-policy decision TTL (seconds) (default: 5) [$VGW_IAM_STANDALONE_POLICY_CACHE_TTL]
   --iam-debug                             enable IAM debug output (default: false) [$VGW_IAM_DEBUG]
```
The common cache stores accounts and credentials for `--iam-cache-ttl`;
`--iam-cache-prune` controls cleanup of expired entries. Standalone IAM
instead uses `--iam-cache-ttl` for derived signing keys (not raw secrets)
and `--iam-standalone-policy-cache-ttl` for identity-policy decisions.
Policy cache hits require the same identity, actions, resource and relevant
request condition values. Standalone caches are size-bounded and do not
use `--iam-cache-prune`. A zero TTL disables the corresponding standalone
cache; `--iam-cache-disable` disables both. Cached keys and decisions can
delay revocation or policy updates until expiry.

`--iam-debug` only instruments the LDAP and S3 IAM backends and requires a
`--log-level` other than `silent`.

## S3 behavior and limits

### Bandwidth limits

Ingress and egress use independent aggregate limits shared by all S3
listeners in a gateway instance, not by a cluster or per user. Excess
traffic waits rather than being rejected. Shaping is below TLS and before
authentication, so it also affects handshakes and health checks on those
listeners. Limits are lifted while the gateway drains during graceful
shutdown.

| Flag | Environment variable |
|---|---|
| `--ingress-bandwidth-limit` | `VGW_INGRESS_BANDWIDTH_LIMIT` |
| `--ingress-bandwidth-burst` | `VGW_INGRESS_BANDWIDTH_BURST` |
| `--egress-bandwidth-limit` | `VGW_EGRESS_BANDWIDTH_LIMIT` |
| `--egress-bandwidth-burst` | `VGW_EGRESS_BANDWIDTH_BURST` |

Rates default to unlimited (`0`). Nonzero rates need explicit units
(e.g. `500MiB`, `1GB`, `10Gbit` per second) and must be between 64 KiB/s
and 1 TiB/s. Use `B` for bytes and `bit` for bits. A burst is the amount
that can be transferred back-to-back after an idle period; explicit
values range from 32 KiB to 2 GiB minus one byte. When omitted, the burst
is 10 ms of traffic, bounded between 64 KiB and 1 MiB.

### SSE-C transport security

The gateway requires HTTPS for requests carrying SSE-C headers. Set
`--disable-sse-c-tls-enforcement` (`VGW_DISABLE_SSE_C_TLS_ENFORCEMENT`)
to allow SSE-C over plaintext HTTP only on a trusted network. This
override does not add SSE-C support to a backend; see the [S3 API reference](./S3-API-reference#sse-c)
for backend and operation restrictions.

### Request behavior

```
   --readonly                                      allow only read operations across all the gateway (default: false) [$VGW_READ_ONLY]
```
The read only option disables all write actions through the gateway. This will only allow S3 API calls that do not change any data in the backend storage system. All API calls that attempt to create, upload, or delete objects through the gateway will get AccessDenied (HTTP Forbidden/403).
***
```
   --disable-strict-bucket-names                   allow relaxed bucket naming (disables strict validation checks) (default: false) [$VGW_DISABLE_STRICT_BUCKET_NAMES]
```
The disable-strict-bucket-names option allows for more relaxed bucket naming conventions. By default, the gateway enforces strict bucket naming rules following AWS S3 standards (e.g., lowercase letters, numbers, hyphens, 3-63 characters). When this option is enabled, these strict validation checks are disabled to allow for more flexible bucket names that may not conform to AWS standards but are needed for compatibility with certain backends or legacy systems.
***
```
   --mp-max-parts value                            maximum number of parts allowed in a multipart upload (default: 10000) [$VGW_MP_MAX_PARTS]
   --copy-object-threshold value                   maximum allowed source object size in bytes for CopyObject; objects larger than this are rejected (default: 5368709120) [$VGW_COPY_OBJECT_THRESHOLD]
```
`--mp-max-parts` sets the maximum number of parts allowed in a multipart
upload. The default of 10,000 matches the AWS S3 limit.

`--copy-object-threshold` limits the source object size for `CopyObject`
on the POSIX, ScoutFS, and Azure backends. On POSIX and ScoutFS it also
limits the number of bytes copied by `UploadPartCopy`, not the total size
of the source object when a range is requested. The value must be positive
and defaults to 5 GiB (5,368,709,120 bytes). The S3 proxy uses the upstream
service's copy limits instead.

## Metrics

```
   --metrics-service-name value, --msn value       service name tag for metrics, hostname if blank [$VGW_METRICS_SERVICE_NAME]
```
Optional when enabling a metrics endpoint, setting the metrics-service-name will override the default hostname for service name metrics tag. By default all metrics are tagged with "service"=$HOSTNAME. See [Metrics](./Metrics) for more details.
***
```
   --metrics-statsd-servers value, --mss value     StatsD server urls comma separated. e.g. 'statsd1.example.com:8125,statsd2.example.com:8125' [$VGW_METRICS_STATSD_SERVERS]
```
Setting metrics-statsd-servers enables sending StatsD metrics to the provided endpoints. The StatsD metrics are sent using InfluxDB flavor StatsD tags. The value for this option is a comma separated list of all endpoints that metrics should be sent to. See [Metrics](./Metrics) for more details.
***
```
   --metrics-dogstatsd-servers value, --mds value  DogStatsD server urls comma separated. e.g. '127.0.0.1:8125,dogstats.example.com:8125' [$VGW_METRICS_DOGSTATS_SERVERS]
```
Setting metrics-dogstatsd-servers enables sending DataDog DogStatsD StatsD metrics to the provided endpoints. The value for this option is a comma separated list of all endpoints that metrics should be sent to. The typical value for this would be the local DataDog agent listening on `127.0.0.1:8125`. See [Metrics](./Metrics) for more details.

## Debugging, profiling, and connections

```
   --log-level value         debug logger verbosity: "silent" (default, no debug output), "debug" (full request/response logging with secrets and tokens masked), or "unsafe" (full logging with NO masking -- prints access keys, secrets, session tokens, and signatures in the clear; only use for local troubleshooting, never in production) (default: "silent") [$VGW_LOG_LEVEL]
   --debug                   enable debug output (deprecated: use --log-level=debug for finer-grained control) (default: false) [$VGW_DEBUG]
```
The three log-level values are parsed case insensitively; any other value fails at startup with `invalid log level "<value>": must be one of 'silent', 'debug', 'unsafe'`. Note that `unsafe` masks nothing, printing access keys, secret keys, session tokens and signatures in the clear, so use it only for local troubleshooting and never in production.

`--debug` is a deprecated alias for `--log-level=debug`. Passing it prints `WARNING: --debug is deprecated; use --log-level=debug for finer-grained control over debug logging` to stderr, and only raises the level when `--log-level` is still at its `silent` default; any explicit `--log-level` wins. Both options also apply to the `versitygw iam` command. See [Debugging](./Debugging) for more details.
***
```
   --pprof value             enable pprof debug on specified port [$VGW_PPROF]
```
The pprof option enables the pprof HTTP server for profiling the gateway while the process is running. See [Profiling](https://github.com/versity/versitygw/wiki/Debugging#profiling) for more information.
***
```
   --keep-alive            enable keep-alive connections (default: false) [$VGW_KEEP_ALIVE]
```
The keep-alive option enables HTTP keep-alive connections. By default, the gateway disables keep-alive to ensure compatibility with a wide range of S3 clients. However, some clients may benefit from keep-alive being enabled. Use this option if you experience connection issues with specific S3 clients.

## Command placement and standalone IAM

```
   --help, -h              show help
```
The help option prints the command usage and exits.
***
Global options must be given before the subcommand, as in `versitygw <global options> iam <iam options>`; one placed after `iam` is rejected with `Incorrect Usage: flag provided but not defined`.

The `iam` command uses these global options: `--access` and `--secret` (both required here, supplying the IAM service root credentials), `--port` (defaults to `:7070` and sets the public IAM API listen addresses), `--cert` and `--key`, `--max-connections` and `--max-requests`, `--cors-allow-origin`, `--health`, `--socket-perm`, `--keep-alive`, `--quiet`, `--log-level`, `--debug`, `--pprof`, `--region` (which only seeds the WebUI region selector, since the IAM and STS APIs always sign in `us-east-1`), `--client-ip-header` and `--trusted-proxies`, and the WebUI options `--webui`, `--webui-cert`, `--webui-key`, `--webui-no-tls`, `--webui-path-prefix`, `--webui-gateways`, `--webui-admin-gateways`, `--webui-iam-gateways` and the [`--webui-oidc-*` options](./WebGUI#single-sign-on-sso). S3-only options, including `--iam-dir`, the gateway IAM backend and cache options, and `--webui-s3-prefix`, have no effect here. The command's own options are documented in [Standalone-IAM-Setup](./Standalone-IAM-Setup).
