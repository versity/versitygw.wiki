# S3 and Admin Access Logging

VersityGW can write separate audit records for S3 and admin API requests:

```text
--access-log <destination>
--admin-access-log <destination>
```

Both options accept:

| Value | Destination |
|---|---|
| A file path | Append to that file, creating it with mode `0644` subject to the process umask |
| `stdout` | Standard output |
| `stderr` | Standard error |
| `-` | Alias for `stdout` |

The stream names are case-insensitive. An empty value disables that audit
logger. File paths should be absolute because some backends can change the
process working directory.

`VGW_ACCESS_LOG` and `VGW_ADMIN_ACCESS_LOG` are the preferred environment
variables. The legacy `LOGFILE` variable is accepted by **both** options and
can unintentionally send both formats to the same destination, so avoid it
when configuring the loggers independently.

## Logging streams are independent

The gateway has several distinct forms of output:

- `--access-log` records S3 API requests in the AWS S3 access-log format.
- `--admin-access-log` records admin API requests in a shorter
  admin-specific format. It works whether admin routes share the S3 listener
  or use a dedicated `--admin-port`.
- `--log-webhook-url` sends S3 access records as JSON to a webhook. It is
  mutually exclusive with `--access-log`, but it can be used with
  `--admin-access-log`.
- The default request summary is separate output written to stdout.
  `--quiet` disables that summary but does **not** disable either access
  logger.
- `--log-level` controls debug request/response logging and does not replace
  audit logging.

S3 and admin records may be sent to the same stream or file, but their field
layouts differ and records are not prefixed with a logger name. Separate
destinations are easier to parse.

## S3 access-log format

The S3 format follows the field order described in the
[Amazon S3 server access log format](https://docs.aws.amazon.com/AmazonS3/latest/userguide/LogFormat.html).
VersityGW writes one space-delimited record per request:

```text
bucket-owner bucket [time] remote-ip requester request-id operation key request-uri http-status error-code bytes-sent object-size total-time turnaround-time referer user-agent version-id host-id signature-version cipher-suite authentication-type host-header tls-version access-point-arn acl-required
```

Example:

```text
acct1 bucket1 [01/August/2023:21:11:52 -0700] 127.0.0.1 acct1 0B9570A292BEE1E5 ListObjectsV2 - http://127.0.0.1:7070/bucket1?list-type=2 200 - 359 0 0 0 - aws-cli/2.2.25 - - SigV4 - AuthHeader s3.us-east-1.amazonaws.com - arn:aws:s3:::/bucket1 Yes
```

## Admin access-log format

Admin records use this field order:

```text
[time] remote-ip requester request-id operation request-uri http-status error-code bytes-sent total-time turnaround-time referer user-agent host-id signature-version cipher-suite authentication-type tls-version
```

The admin logger covers user-management, bucket-owner, bucket-listing, live
session, and other routes described in [Admin APIs](./Admin-APIs).

## Containers and Kubernetes

For containers, prefer standard streams and let the container runtime or
cluster logging agent collect, retain, and rotate them:

```bash
docker run --name versitygw \
  -e VGW_ACCESS_LOG=stdout \
  -e VGW_ADMIN_ACCESS_LOG=stderr \
  -e VGW_QUIET=true \
  ... \
  ghcr.io/versity/versitygw:latest
```

`-` can replace `stdout`, but the explicit name is clearer in deployment
configuration. `--quiet` in this example removes the default request summary
so stdout contains the S3 audit stream rather than two request logs.

With the Helm chart:

```yaml
gateway:
  accessLog: stdout
  quiet: true

extraEnv:
  - name: VGW_ADMIN_ACCESS_LOG
    value: stderr
```

The chart maps `gateway.accessLog` to `VGW_ACCESS_LOG`; admin audit logging
can be added to the gateway container through `extraEnv`.

If file output is required in a container, place it on a mounted persistent
volume. Files written only to the container filesystem disappear when the
container is replaced. A sidecar tailing a file adds rotation and inode
coordination that standard-stream logging avoids.

## File rotation

VersityGW appends to file destinations and does not rotate them by size or
age. Use an external tool such as `logrotate`:

1. Rename the active file according to the rotator's policy.
2. Send `SIGHUP` to the gateway.
3. VersityGW closes the old descriptor and opens the original configured
   path, creating it if needed.

Example `logrotate` configuration for a systemd service:

```text
/var/log/versitygw/s3-access.log /var/log/versitygw/admin-access.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    sharedscripts
    postrotate
        systemctl kill --kill-who=main --signal=HUP versitygw.service
    endscript
}
```

For a Docker container using file destinations:

```bash
docker kill --signal=HUP versitygw
```

`SIGHUP` reloads every configured S3 and admin log file, not just the file
that was rotated. It also reloads gateway TLS certificates. If a file cannot
be closed or reopened, the gateway reports the HUP error and shuts down, so
the configured directory must remain mounted and writable.

For `stdout`, `stderr`, and `-`, `SIGHUP` does not close or replace the
stream; it only writes a new `log starts ...` marker. Rotate standard streams
through the container runtime, journald, or the process supervisor instead.
