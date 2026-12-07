The following examples assume a localhost gateway running on port 7070 with a self-signed cert using the following credentials, adjust these options in the examples for your use: <br>
```
access key: myaccess
secret key: mysecret
endpoint: https://127.0.0.1:7070
```

example:
```
ROOT_ACCESS_KEY=myaccess ROOT_SECRET_KEY=mysecret ./versitygw --cert $PWD/cert.pem --key $PWD/cert.key posix /tmp/gw
```

***

* [aws-cli](./S3-Client-Configuration#aws-cli)
* [s3cmd](./S3-Client-Configuration#s3cmd)
* [mc](./S3-Client-Configuration#mc)
* [Cyberduck](./S3-Client-Configuration#Cyberduck)
* [Session credentials](./S3-Client-Configuration#session-credentials)

***

## aws cli
link to docs: [https://aws.amazon.com/cli/](https://aws.amazon.com/cli/)

set the following env vars:
```
export AWS_ACCESS_KEY_ID=myaccess
export AWS_SECRET_ACCESS_KEY=mysecret
export AWS_ENDPOINT_URL=https://127.0.0.1:7070
```

use `--no-verify-ssl` option for self signed certs

example:
```
aws --no-verify-ssl s3 ls s3://
```

## s3cmd
link to docs: [https://s3tools.org/s3cmd](https://s3tools.org/s3cmd)

create a configuration file such as `s3cfg.local`:
```
# Setup endpoint
host_base = 127.0.0.1:7070
host_bucket = 127.0.0.1:7070
bucket_location = us-east-1
use_https = True

# Setup access keys
access_key =  myaccess
secret_key = mysecret

# Enable S3 v4 signature APIs
signature_v2 = False
```

use `--no-check-certificate` option for self signed certs <br>
use `-c <file>` option to specify config

example:
```
s3cmd --no-check-certificate -c ./s3cfg.local ls s3://
```

## mc
link to GitHub: [https://github.com/minio/mc](https://github.com/minio/mc)

setup alias, we will call this `local`

```
mc alias s --insecure local https://127.0.0.1:7070 myaccess mysecret
```

use `--insecure` option for self signed certs

example:
```
mc ls --insecure local
```

## Cyberduck
Add new service bookmark by selecting the "+" at the bottom left of the main page.<br>
Select type as "Amazon S3"<br>
Fill out Server, Port, Access Key ID, Secret Access Key<br>

example:<br>
![cyberduck_config](https://github.com/versity/versitygw/assets/2184287/6557e405-cac7-404a-9ff1-1123ebd9518f)

For http (non SSL) endpoint, use this profile: [S3-(HTTP)](https://profiles.cyberduck.io/S3%20(HTTP).cyberduckprofile)

accept server certificate when asked

***

## Session credentials

The examples above all use a long-lived access key and secret. Temporary credentials from `AssumeRole` or `AssumeRoleWithWebIdentity` on the standalone IAM service — which listens on its own port, separate from the S3 endpoint — carry a third component, a session token (`AWS_SESSION_TOKEN` for the aws cli and most SDKs, `aws_session_token` in a profile), and authenticate only against a gateway started with `--iam-standalone-endpoint`. Clients that offer only an access key and a secret field, including some GUI browsers, cannot use session credentials at all — use a long-lived IAM access key with those.

See [STS & Web Identity](./STS-Web-Identity) for how to obtain session credentials, and [IAM API Reference](./IAM-API) for pointing `aws iam` and `aws sts` at the IAM service's own endpoint.
