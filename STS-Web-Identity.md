The [standalone IAM service](./Standalone-IAM) can turn an ID token issued by an external OpenID Connect provider into temporary S3 credentials. A CI job, a Kubernetes pod, or any workload that already holds an OIDC token can therefore talk to the S3 gateway without a long-lived access key ever being created, distributed, or rotated.

## Table of Contents
- [The federation flow](#the-federation-flow)
- [Registering an OIDC provider](#registering-an-oidc-provider)
- [Automatic thumbprint fetching](#automatic-thumbprint-fetching)
- [Private and isolated providers](#private-and-isolated-providers)
- [Role trust policies](#role-trust-policies)
- [Exchanging a token for credentials](#exchanging-a-token-for-credentials)
- [Assuming a role with SigV4 credentials](#assuming-a-role-with-sigv4-credentials)
- [How the token is validated](#how-the-token-is-validated)
- [Session policies](#session-policies)
- [GetCallerIdentity](#getcalleridentity)
- [Session credential limits](#session-credential-limits)
- [Worked example with GitHub Actions](#worked-example-with-github-actions)
- [Troubleshooting](#troubleshooting)

---

## The federation flow

```mermaid
sequenceDiagram
    participant Adm as Administrator
    participant IdP as OIDC provider
    participant IAM as Standalone IAM service
    participant App as Workload
    participant GW as S3 gateway

    Adm->>IAM: CreateOpenIDConnectProvider (Url, ClientIDList)
    IAM->>IdP: TLS handshake (thumbprint auto-fetch)
    Adm->>IAM: CreateRole (trust policy naming the provider ARN)
    Adm->>IAM: PutRolePolicy (S3 permissions)

    App->>IdP: request an ID token for the audience
    IdP-->>App: signed JWT
    App->>IAM: AssumeRoleWithWebIdentity (unauthenticated)
    IAM->>IdP: /.well-known/openid-configuration, then JWKS
    IAM-->>App: ASIA... + SecretAccessKey + SessionToken + Expiration

    App->>GW: S3 request signed with the session credentials
    GW->>IAM: private endpoint: resolve session, evaluate policy
    IAM-->>GW: role policy decision + session policy decision
    GW-->>App: S3 response
```

Two steps carry behavior that is specific to this implementation:

- `AssumeRoleWithWebIdentity` carries no credentials of its own — the ID token *is* the credential. What the service checks, and in which order, is [Validation order](#validation-order).
- The gateway resolves the session over its [private endpoint](./Standalone-IAM-Setup) to the IAM service, and authorizes each request against the intersection of the role's inline policy and the optional session policy, on top of the usual bucket policy and ACL checks.

The IAM service needs outbound access to the identity provider: once at enrollment unless auto-fetch is disabled or the provider is plaintext HTTP, and on every assume request that misses the JWKS cache. The secure default requires verified HTTPS at a public address. Explicit endpoint-policy flags support private HTTPS and loopback sidecars; see [Private and isolated providers](#private-and-isolated-providers).

---

## Registering an OIDC provider

`CreateOpenIDConnectProvider` is an ordinary IAM action, and [IAM API](./IAM-API) carries its parameter table and signing rules. What follows is what a federation user needs on top of them.

```bash
aws --endpoint-url http://iam.example.com:7070 iam create-open-id-connect-provider \
    --url https://token.actions.githubusercontent.com \
    --client-id-list versitygw-ci
```

Every other provider action addresses the provider by its ARN, which is derived from the URL by stripping the scheme: `arn:aws:iam::000000000000:oidc-provider/<url without https://>`. A provider with a path, `https://studio.datachain.ai/api`, becomes `…:oidc-provider/studio.datachain.ai/api`. The account ID is always `000000000000` — the service models a single fixed account — and an ARN naming any other account returns `AccessDenied` / `User: arn:aws:iam::000000000000:root is not authorized to perform this action on resource: <arn>` at HTTP 403.

An account may hold at most 100 providers; beyond that the call returns `LimitExceeded` / `Cannot exceed quota for OpenIDConnectProvidersPerAccount: 100` with HTTP 409. Registering a URL that already exists returns `EntityAlreadyExists` / `Provider with url https://<url> already exists.`, also HTTP 409.

### Provider URL rules

The URL is validated before anything else happens, in this order:

| Input | Code | Message |
|---|---|---|
| Absent or empty | `ValidationError` | `1 validation error detected: Value at 'url' failed to satisfy constraint: Member must not be null` |
| Longer than 255 characters (measured on the raw URL, `https://` included) | `ValidationError` | `1 validation error detected: Value at 'url' failed to satisfy constraint: Member must have length less than or equal to 255` |
| No scheme at all, e.g. `example.com` | `ValidationError` | `Invalid Open ID Connect Provider URL` |
| A scheme other than https, e.g. `http://example.com` | `InvalidInput` | `Invalid Open ID Connect Provider URL. The URL must begin with https://.` — HTTP is accepted only with `--oidc-allow-insecure-transport` |
| Unparseable, or an empty host | `ValidationError` | `Invalid Open ID Connect Provider URL` |
| Userinfo, a query string, a fragment, or an explicit port | `InvalidInput` | `Invalid Open ID Connect Provider URL.` — an explicit port is accepted only with `--oidc-allow-private-endpoints` |
| A hostname whose labels are not DNS-legal, e.g. `exa_mple.com` | `InvalidInput` | `Invalid Open ID Connect Provider URL.` |

The userinfo/query/fragment/port and invalid-hostname cases use
`Invalid Open ID Connect Provider URL.` **with** a trailing period. Scheme
and parse failures use variants **without** one.

- **A path is allowed.** Only userinfo, query, fragment and an explicit port are rejected. `https://studio.datachain.ai/api` is a legal provider URL.
- **An IP literal host is accepted** by the URL validator (IPv4 or IPv6), but thumbprint auto-fetch and JWKS retrieval reject loopback, private, and link-local addresses unless `--oidc-allow-private-endpoints` is enabled.
- **A trailing slash is part of the provider's identity.** `https://idp.example.com` and `https://idp.example.com/` are two distinct providers with two distinct ARNs, and a token's `iss` must match the registered form exactly.
- **The URL is never case-folded.** `https://EXAMPLE.com` and `https://example.com` are different providers.

### Client IDs

`ClientIDList` holds the audience values the IdP will put in the token's `aud` (or `azp`) claim. At assume time the effective audience must be an **exact, case-sensitive** member of this list, or the token is rejected. More than 100 entries yields `LimitExceeded` / `Cannot exceed quota for ClientIdsPerOpenIdConnectProvider: 100` (HTTP 409); an entry over 255 characters yields `ValidationError` / `…Value at 'clientID' failed to satisfy constraint: Member must have length less than or equal to 255`.

There is no minimum length, no character-set check, and no de-duplication at create time. A provider with an **empty** `ClientIDList` can never satisfy the audience check, so no token will ever be accepted for it; if you create a provider without `--client-id-list`, add one with `AddClientIDToOpenIDConnectProvider` before trying to federate.

### Thumbprints

By default, thumbprints are a trust anchor for later discovery and JWKS
fetches, which is what makes an IdP behind a private CA usable. They are
ignored when `--oidc-allow-insecure-transport` disables TLS authentication.

| Condition | Result |
|---|---|
| More than 5 entries | `InvalidInput` / `Thumbprint list must contain fewer than 5 entries.` — despite the wording, exactly 5 is accepted |
| An entry that is not exactly 40 characters | `InvalidInput` / `Thumbprint must be exactly 40 characters.` |
| An empty list on `UpdateOpenIDConnectProviderThumbprint` | `InvalidInput` / `Thumbprint list must contain at least one entry.` |
| `ThumbprintList` omitted entirely on create | The service fetches one — see [Automatic thumbprint fetching](#automatic-thumbprint-fetching) |

Thumbprints are **not** checked for hex characters — a 40-character run of `z` is accepted and stored. They are lowercased on storage, so an uppercase submission reads back lowercase.

### Managing an existing provider

[IAM API](./IAM-API) has the full CRUD surface, including the ordered ARN validation and the two different `NoSuchEntity` wordings. The behaviors that matter to federation are:

| Action | Behavior |
|---|---|
| `AddClientIDToOpenIDConnectProvider` | Takes a single scalar `ClientID`, not a list. Idempotent, and that check runs *before* the 100-entry quota, so re-adding to a full provider still succeeds. |
| `RemoveClientIDFromOpenIDConnectProvider` | Removes the first exact, case-sensitive match. No lower bound — the list can be emptied. |
| `UpdateOpenIDConnectProviderThumbprint` | **Replaces** the whole list; it is not a merge. `ThumbprintList` is required here and auto-fetch never applies, whatever the service was started with. |
| `DeleteOpenIDConnectProvider` | Not idempotent. There is no conflict check: a provider can be deleted while role trust policies still name its ARN. |

Deleting a provider does not invalidate sessions already issued through it, and it does not touch the roles that trusted it. Those roles simply stop working: their trust statements no longer resolve to a provider, and `AssumeRoleWithWebIdentity` returns `AccessDenied` / `Not authorized to perform sts:AssumeRoleWithWebIdentity`.

Provider tag keys are compared byte for byte, unlike user and role tag keys which are compared case-insensitively — `env` and `ENV` are two independent tags on a provider. See [IAM API](./IAM-API) for the rest of the tagging semantics.

---

## Automatic thumbprint fetching

When `CreateOpenIDConnectProvider` is called with `ThumbprintList` **entirely omitted**, the service obtains a thumbprint itself:

1. The host is taken from the provider URL up to the first `/`, so a provider with a path dials only its host.
2. The hostname is resolved once with a single DNS lookup. A lookup failure, or a lookup that returns no addresses, aborts the fetch.
3. **SSRF guard.** If *any* resolved address is loopback, RFC 1918 private, link-local unicast, link-local multicast, unspecified, or multicast, the fetch is refused before a connection is attempted. This covers `169.254.169.254` and other cloud metadata endpoints. `--oidc-allow-private-endpoints` explicitly waives this address check.
4. The service dials the first pre-validated address on port **443**, or the provider's explicit port when private endpoints are allowed, never re-resolving the hostname. This closes the DNS-rebinding window. The original hostname is presented via SNI.
5. The TLS handshake is **fully verified** by default: the presented chain must validate against the host system's trust store and match the provider hostname. `--oidc-allow-insecure-transport` disables this verification.
6. The thumbprint is the SHA-1 hash of the DER bytes of the **last (top-most) certificate in the chain the peer presented** — the intermediate or root CA, not the leaf — hex-encoded and lowercased. Exactly one thumbprint is stored.

The whole operation, DNS included, is bounded by an 8 second timeout.

Step 5 is why the handshake must be verified: the certificate observed here is **persisted as a long-lived trust anchor** and compared against every future JWKS fetch for this provider (see [Discovery and JWKS fetching](#discovery-and-jwks-fetching)), so an unauthenticated handshake would let an active network or DNS attacker pin a chain they control.

Without endpoint relaxations, a private or self-hosted IdP on an internal CA
cannot use auto-fetch. With private endpoints enabled, a private HTTPS IdP
can use auto-fetch only if its certificate already verifies through the
IAM host's system trust store. Insecure transport also permits auto-fetch
from an untrusted HTTPS endpoint, but doing so pins a certificate obtained
over an unauthenticated connection and provides no security benefit while
that flag remains enabled.

Any failure — DNS, a disallowed address, a dial error, or a verification failure — is reported identically, with the reason written only to the debug log:

```
Code:    OpenIdIdpCommunicationError
Message: Could not connect to https://<provider-url>
HTTP:    400
```

Supply `ThumbprintList` explicitly for such providers, having obtained the fingerprint through some independently verified channel.

### Disabling automatic fetching

```
   --disable-oidc-thumbprint-autofetch              reject CreateOpenIDConnectProvider requests that omit ThumbprintList instead of auto-fetching it over an outbound TLS connection (default: false) [$VGW_IAM_DISABLE_OIDC_THUMBPRINT_AUTOFETCH]
```

This flag belongs to the `versitygw iam` subcommand and defaults to `false`. Set it in deployments that are air-gapped or that restrict egress, where the IAM service must make no outbound connection of its own during provider enrollment. The Helm chart exposes it as `iamServer.disableOidcThumbprintAutofetch`.

With the flag set, a `CreateOpenIDConnectProvider` request that omits `ThumbprintList` is rejected outright and **no outbound connection is attempted at all**:

```
Code:    ValidationError
Message: 1 validation error detected: Value at 'thumbprintList' failed to satisfy constraint: Member must not be null
HTTP:    400
```

> [!IMPORTANT]
> This flag does **not** disable the network fetch that happens at `AssumeRoleWithWebIdentity` time. Every assume request that misses the cache still retrieves the issuer's `/.well-known/openid-configuration` document and its JWKS over HTTPS. There is no flag to turn that off and no way to preload a key set, so a standalone IAM service with no outbound network access can register providers but can never complete a web identity exchange.

### Computing a thumbprint yourself

Take the **last** certificate in the chain the issuer presents and SHA-1 hash it:

```bash
openssl s_client -connect token.actions.githubusercontent.com:443 \
    -servername token.actions.githubusercontent.com -showcerts </dev/null 2>/dev/null \
  | awk '/-----BEGIN CERTIFICATE-----/{n++} n{print > ("cert-" n ".pem")}'

openssl x509 -in "$(ls cert-*.pem | sort -V | tail -1)" -noout -fingerprint -sha1 \
  | sed 's/.*=//' | tr -d ':' | tr 'A-Z' 'a-z'
```

The value produced this way is byte-identical to what auto-fetch stores. Run it from a host you trust and compare the result against a fingerprint the IdP operator published out of band.

You may register up to five thumbprints, which is how you stage a CA rotation: add the new anchor alongside the old one with `UpdateOpenIDConnectProviderThumbprint` (remembering that it replaces the whole list), then drop the old one once the IdP has switched.

---

## Private and isolated providers

Two `versitygw iam` flags relax the secure public-provider defaults:

```
   --oidc-allow-private-endpoints   allow OIDC provider URLs that resolve to loopback/private/link-local addresses and that carry an explicit port [$VGW_IAM_OIDC_ALLOW_PRIVATE_ENDPOINTS]
   --oidc-allow-insecure-transport  allow plaintext http OIDC provider URLs and skip TLS certificate verification for https ones [$VGW_IAM_OIDC_ALLOW_INSECURE_TRANSPORT]
```

The first flag changes **where** the service may connect, not how TLS is
authenticated. It allows private, loopback, link-local, unspecified, and
multicast targets and explicit ports. HTTPS hostname, chain, and registered
thumbprint checks still apply.

The second changes **how** the provider is authenticated. It permits HTTP
provider URLs, HTTP discovery/JWKS URLs and redirects, and accepts any
certificate presented by an HTTPS provider without hostname, CA-chain, or
thumbprint verification. It does not waive the private-address guard or
explicit-port restriction, so a loopback sidecar normally needs both flags.

| Deployment | Flags | Thumbprint guidance |
|---|---|---|
| Public HTTPS IdP | Neither | Omit to auto-fetch, or supply explicitly |
| Private HTTPS IdP with public/system-trusted CA | `--oidc-allow-private-endpoints` | Auto-fetch is available |
| Private HTTPS IdP with internal CA | `--oidc-allow-private-endpoints` | Supply through an independently verified channel |
| HTTP loopback sidecar | Both | Omit; HTTP presents no certificate and stores an empty list |

For an HTTPS provider with an explicit port:

```bash
aws --endpoint-url http://127.0.0.1:7070 iam \
  create-open-id-connect-provider \
  --url https://spire-oidc.spire.svc.cluster.local:8443 \
  --client-id-list versitygw \
  --thumbprint-list '<40-character CA SHA-1 thumbprint>'
```

For a loopback HTTP sidecar:

```bash
aws --endpoint-url http://127.0.0.1:7070 iam \
  create-open-id-connect-provider \
  --url http://127.0.0.1:8080 \
  --client-id-list versitygw
```

The HTTP provider ARN contains the retained scheme:

```
arn:aws:iam::000000000000:oidc-provider/http://127.0.0.1:8080
```

Its token `iss` must be exactly `http://127.0.0.1:8080`, and trust-policy
condition keys use that same full prefix. HTTPS providers continue to use the
scheme-stripped ARN form.

> [!WARNING]
> Allowing private endpoints removes the barrier that prevents the IAM
> process from reaching cloud metadata services and internal control planes.
> Discovery documents can select a JWKS URI and both responses can redirect,
> so the relaxation applies beyond the originally registered host. Restrict
> provider administration, constrain IAM egress to the intended IdP, and
> explicitly deny metadata addresses such as `169.254.169.254`.

> [!DANGER]
> Insecure transport disables all cryptographic server authentication,
> including a configured `ThumbprintList`. An attacker able to intercept or
> redirect the network path can substitute discovery metadata and signing
> keys, then mint tokens accepted by the IAM service. Use this mode only for
> a loopback-bound sidecar in the IAM pod or an equivalently isolated network
> namespace; private HTTPS is the preferred deployment.

The one-resolution/direct-IP DNS-rebinding defense, 8-second fetch timeout,
five-redirect cap, 1 MiB body cap, JWKS key limits, cache, and forced-refresh
rate limit remain active under both flags. See
[Standalone IAM Setup](./Standalone-IAM-Setup#private-and-isolated-oidc-providers)
for deployment safeguards and Helm configuration.

---

## Role trust policies

A role's `AssumeRolePolicyDocument` decides *who* may assume it. Its grammar is close to the inverse of an [identity policy](./IAM-Policies):

| Element | Identity policy | Trust policy |
|---|---|---|
| `Principal` | Forbidden | **Required** |
| `NotPrincipal` | Forbidden | Forbidden, with a distinct message per effect |
| `Action` / `NotAction` | Required, vendor-prefixed | Exactly one required; only the trust actions below are accepted on write |
| `Resource` / `NotResource` | Required | **Forbidden** |
| `Condition` | Optional | Optional, but effectively mandatory for shared providers |

### Trust policy grammar

- `Version`, if present, must be `2008-10-17` or `2012-10-17`; policy variables (`${…}`) are substituted only under `2012-10-17`. A bad value returns `MalformedPolicyDocument` / `The policy must contain a valid version string`.
- The usual document skeleton applies, with these exact messages: an absent or empty `Statement` gives `Could not parse the policy: Statement is empty!`; duplicate non-empty `Sid` values give `The Statement Ids in the policy are not unique`; a missing `Effect` gives `Missing required field Effect` and any value other than `Allow`/`Deny` gives `Invalid effect: <value>`.
- `Principal` must be a JSON object. A bare string — including `"*"` — yields `Principal must be a JSON object.`; an empty object yields `Missing required field Principal cannot be empty!`. Only the keys `AWS`, `Service` and `Federated` are accepted; anything else yields `Invalid principal in policy: "<key>"`. `CanonicalUser` is deliberately unsupported.
  - `Federated` values are the OIDC provider ARNs, as a string or an array. This is the only principal form web identity federation consults.
  - `Service` values are checked against a fixed list of `s3.amazonaws.com`, `sts.amazonaws.com`, `iam.amazonaws.com`. Anything else — `ec2.amazonaws.com` included, which real AWS accepts — yields `Invalid principal in policy: "SERVICE":"<value>"`.
  - `AWS` values are used by signed `AssumeRole`. Use `*`, the local account, or a valid local user, role or assumed-role session ARN. Unknown users or roles, other accounts, and embedded wildcards in ARNs are rejected on write.
- `NotPrincipal` is always rejected: with `Allow` the message is `Allow with NotPrincipal is not allowed.`, otherwise `AssumeRole policy must not contain NotPrincipal field.`
- New or updated policies accept only these exact action names: `sts:AssumeRole`, `sts:AssumeRoleWithSAML`, `sts:AssumeRoleWithWebIdentity`, `sts:TagSession`, `sts:SetSourceIdentity` and `sts:SetContext`. Wildcards are rejected on write, but existing stored policies using legacy `sts:` patterns still evaluate. Accepting a trust action name does not imply the corresponding feature is implemented.
- `Resource` yields `Has prohibited field Resource`; `NotResource` yields `AssumeRole policy must not contain resources.`
- The document may be at most **2048 bytes**; exceeding it returns `LimitExceeded` / `Cannot exceed quota for ACLSizePerRole: 2048` with HTTP 409, but only after the grammar check passes, so a document that is both oversized and malformed reports the grammar error.
- Duplicate JSON keys are rejected at any nesting depth, and unknown fields inside a statement are rejected outright — a typo such as `"Conditon"` is a hard error, not a silently ignored key.

For web identity, only statements whose `Action`/`NotAction` covers
`sts:AssumeRoleWithWebIdentity` and whose `Principal.Federated` resolves
to a registered provider whose URL equals the token's issuer are considered.
Legacy stored trust policies can use case-insensitive action globs, so
`sts:*` and `sts:AssumeRole*` match; newly created or updated policies
must use the exact action names listed above. `Principal.AWS` and
`Principal.Service` statements are ignored for this flow. A matching
`Deny` beats every `Allow`, and a `Condition` that cannot be evaluated is
treated as a `Deny`.

### A scoped trust policy

A good trust policy pins both the audience and the subject:

```json
{
  "Version": "2012-10-17",
  "Statement": {
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::000000000000:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "versitygw-ci"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:acme/backups:ref:refs/heads/*"
      }
    }
  }
}
```

Condition keys here are prefixed with the **scheme-stripped provider URL**, so they read `token.actions.githubusercontent.com:sub` rather than a bare `sub`, and any top-level claim beyond the well-known ones is exposed as `<provider-url>:<claim>`. Key names are matched case-insensitively; values are not. [Policy Conditions](./Policy-Conditions) lists the keys a trust policy sees, the claim-to-string coercion rules, and every operator available.

### Shared providers require a tenancy condition

Many public OIDC issuers mint tokens for *every* customer of the service, so trusting the issuer alone would trust the whole internet. For a list of known shared-audience providers, versitygw rejects a trust policy at write time unless its `Condition` scopes that provider's tenancy claim:

```
MalformedPolicyDocument: The trust policy trusts shared OpenID Connect provider
"token.actions.githubusercontent.com" without a Condition scoping
"token.actions.githubusercontent.com:sub" to your own tenant.
```

| Provider URL | Required condition key |
|---|---|
| `token.actions.githubusercontent.com`, `vstoken.actions.githubusercontent.com`, `oidc-configuration.audit-log.githubusercontent.com`, `gitlab.com`, `agent.buildkite.com`, `app.terraform.io`, `oidc.codefresh.io`, `studio.datachain.ai/api`, `scalr.io`, `tokens.cloud.shisho.dev`, `proidc.upbound.io` | `<url>:sub` |
| `api.pulumi.com/oidc`, `sandboxes.cloud`, `oidc.vercel.com` | `<url>:aud` |
| `sts.windows.net/33e01921-4d64-4f8c-a055-5bdaffd5e33d` (Microsoft Sentinel) | `sts:RoleSessionName` |
| `cognito-identity.amazonaws.com` (a bare identifier, not an ARN) | `cognito-identity.amazonaws.com:aud`, else `A condition block must be present for the Cognito provider` |

What counts as "scoping":

- The condition must use a **positive** string operator: `StringEquals`, `StringLike`, or `StringEqualsIgnoreCase`, optionally qualified with `ForAllValues:` or `ForAnyValue:`. The `Not…` variants do not count.
- At least one value must be neither empty nor `"*"`.
- Under `StringLike` specifically, a value made up entirely of wildcard characters is rejected — `"*"`, `"**"`, `"?"` and `"*?*"` all fail. Under `StringEquals`, `*` and `?` are literal characters, so `"**"` passes.

A private or self-hosted provider that is not on this list imposes no extra requirement, but scoping the subject is still the right thing to do.

### Updating a trust policy

`UpdateAssumeRolePolicy` replaces a role's trust policy wholesale. It runs the same grammar validation, the same shared-provider tenancy check, and the same 2048-byte limit as `CreateRole`, and it takes effect immediately for new assume requests. Sessions already issued are unaffected — they keep the permissions they were minted with until they expire.

---

## Exchanging a token for credentials

`AssumeRoleWithWebIdentity` is the **only** route on the whole IAM/STS endpoint that requires no credentials. It is not merely tolerant of a bad signature: the request never reaches the authentication middleware, so a signature, if one is present, is never checked at all. That is by design — the caller has no identity yet, and the ID token is itself the credential being presented. It shares the listener with everything else and is told apart by `Version=2011-06-15`.

What actually gates the call is therefore the combination of the role's trust policy, the provider's client ID list, and the token's signature. The only server-side throttles are the global `--max-requests` limiter, if you have configured one, and the 1000-live-sessions-per-role cap.

### Request parameters

Send `RoleArn`, `RoleSessionName` and `WebIdentityToken`. `RoleArn` must equal the role's stored ARN **exactly**, path included. Optional parameters include `DurationSeconds`, inline `Policy` and `MinimumSessionTokenSize`. `PolicyArns` and `ProviderId` are rejected with `InvalidInput`.

A non-numeric `DurationSeconds` returns `MalformedInput` with an empty message; a value above the role's `MaxSessionDuration` returns `ValidationError` / `The requested DurationSeconds exceeds the MaxSessionDuration set for this role.` The default is **3600 regardless of the role's own `MaxSessionDuration`**.

> [!WARNING]
> Send this request as a **POST with an `application/x-www-form-urlencoded` body**, not as a GET with query parameters. The IAM listener's request-header buffer is 8 KiB, and a real ID token in a query string will usually overflow it. When it does, the request is rejected by the HTTP layer before routing: the caller gets HTTP 500 `InternalFailure` and **no line is written to the access log**. Every AWS SDK and the AWS CLI already use POST here.

The call needs no credentials, so it works with `--no-sign-request` or with none configured at all:

```bash
aws --endpoint-url http://iam.example.com:7070 --region us-east-1 \
    sts assume-role-with-web-identity \
    --role-arn arn:aws:iam::000000000000:role/gha-backups \
    --role-session-name ci-run-1234 \
    --web-identity-token "$TOKEN"
```

### Response

The response uses AWS's `AssumeRoleWithWebIdentityResponse` shape:

| Element | Value |
|---|---|
| `Audience` | The **effective** audience — `azp` when the token carried one, otherwise `aud`. Omitted when empty. |
| `AssumedRoleUser.Arn` | `arn:aws:sts::000000000000:assumed-role/<RoleName>/<RoleSessionName>` — note the `sts` service and `assumed-role` resource type, not the role's own `arn:aws:iam::…:role/…`. `AssumedRoleId` is `<RoleId>:<RoleSessionName>`, the role ID being `AROA` plus 17 characters. |
| `Provider` | The **raw `iss` claim**, scheme included — not the provider ARN. |
| `SessionTokenSize` | Length in bytes of the issued `Credentials.SessionToken`. |
| `SessionTokenUtilization`, deprecated `PackedPolicySize` | Both are `floor(100 × SessionTokenSize / 4096)`. They describe the token, not the inline policy. |

Both assume actions always return all three token-size fields, even without
a `Policy`. Both accept `MinimumSessionTokenSize`, an optional integer from
0 to 4096. It does not shrink the natural token; values above its natural
length pad the token to the requested size rounded up to a multiple of four
(for example, `1001` produces `1004`). Empty or non-integer input returns
`MalformedInput`; an integer outside the allowed range returns
`ValidationError`. The inline session policy still has its separate 2048-byte limit.

### Using the session credentials

The S3 gateway reads `X-Amz-Security-Token` from the request, resolves the session over the private endpoint to the IAM service, and receives back only a derived SigV4 signing key — the session's secret never crosses that channel. Presigned URLs work too; the token rides in the signed canonical query string.

On the public IAM API there is one extra rule for header-based SigV4 with an `ASIA…` key: `X-Amz-Security-Token` must appear in `SignedHeaders` alongside `host`. Presigned (query) requests need only `host`. Pairing a security token with the root account or any `AKIA…` key is rejected up front with `InvalidClientTokenId`.

Session credentials only work when the S3 gateway is running against the standalone IAM service. Other gateway IAM backends reject session credentials.

## Assuming a role with SigV4 credentials

Use `AssumeRole` when the caller already has an IAM user's access key or a
live role session. Sign for service `sts` in `us-east-1`; include the session
token when chaining from a role. The root account cannot assume roles.

```bash
aws --endpoint-url https://iam.example.com:7070 --region us-east-1 \
    sts assume-role \
    --role-arn arn:aws:iam::000000000000:role/data-reader \
    --role-session-name import-job
```

The target role must trust the caller for `sts:AssumeRole`. A matching
explicit `Deny` on either the trust or caller policy side wins. In this
single-account service:

- A trust `Allow` naming the user ARN, session ARN or `AWS: "*"` does not need
  a separate identity-policy `Allow`.
- An `Allow` naming the calling session's role ARN does not need a separate
  identity-policy `Allow`, but the caller's session policy still limits it.
- An `Allow` delegating to the account (`000000000000` or its root ARN) also
  needs an identity-policy `Allow` on the target role ARN. This does not
  permit the root credential itself to assume roles.

Besides `RoleArn` and `RoleSessionName`, the request accepts `DurationSeconds`,
`ExternalId`, inline `Policy` and `MinimumSessionTokenSize`. The trust and
caller policies can test `sts:ExternalId` and `sts:RoleSessionName`.
Duration defaults to 3600 seconds and cannot exceed the role's
`MaxSessionDuration`; when chaining, the ceiling is also 3600 seconds.
Managed session policies, session tags, provided contexts and source
identity are unsupported. MFA parameters cannot be used because the
service does not provision MFA devices.

---

## How the token is validated

### Validation order

The order matters, because it decides which error you see when more than one thing is wrong.

1. Request shape, in this order: parameter presence, length and character set; `PolicyArns`/`ProviderId` rejection; `DurationSeconds` parsing and range; session `Policy` size, character set and identity-policy grammar.
2. **Structural JWT parse — the signature is not verified yet.** A token that is not a well-formed JWT fails here with `InvalidIdentityToken` / `The ID Token provided is not a valid JWT. (You may see this error if you sent an Access Token)`. This runs *before* the role is looked up, so a malformed token gets the same answer whether or not the role exists.
3. `RoleArn` is parsed to a role name, the role is loaded, and the supplied ARN must equal the role's stored ARN exactly.
4. `DurationSeconds` against the role's `MaxSessionDuration`.
5. `iss` must be present and a non-empty string.
6. Audience resolution, including the `azp` override.
7. **Trust policy evaluation.**
8. The provider is re-read, and the effective audience must be an exact member of its `ClientIDList`.
9. **Signature verification** against the JWKS fetched from the issuer.
10. `exp`, then `iat`, `sub` and `nbf`.
11. Credentials are minted and the session stored.

Two consequences are worth internalizing:

- The trust policy is evaluated **before** the signature. A token with a garbage signature that also fails the trust policy reports the trust failure, never a signature error.
- `exp` is checked **after** signature verification. An expired token presented while the IdP is unreachable reports the IdP-communication error, not `ExpiredTokenException`.

The issuer is matched by stripping a leading `https://` from `iss` and comparing the remainder for **exact string equality** against a registered provider's stored URL. Only `https://` is stripped, so an `iss` with any other scheme can never match; and a trailing slash difference is a mismatch.

### Audience resolution and azp

The `aud` claim may be a single string or an array; empty strings are dropped.

- If `azp` is present and non-empty, it is **always** the effective audience — even when `aud` holds exactly one value. The original `aud` value or values are then additionally exposed as `<provider-url>:oaud`.
- If `azp` is absent and `aud` holds more than one value, the token is rejected: `InvalidIdentityToken` / `Token audience contains more than one audience while authorized party is not present`. This is a hard requirement, not a warning.
- If there is no usable `aud` at all, the token is rejected with the generic `InvalidIdentityToken` claims message.

The **effective** audience is what the trust policy's `<provider-url>:aud` key holds, what the `ClientIDList` membership check compares, and what the response's `Audience` element reports.

### Discovery and JWKS fetching

To verify a signature the service fetches
`<provider-url>/.well-known/openid-configuration`, then the `jwks_uri` it
advertises. The provider URL is HTTPS unless insecure transport explicitly
allowed an HTTP provider.

- The discovery document's `issuer` field must equal the registered provider endpoint **exactly**, including scheme, explicit port, and trailing slash. `jwks_uri` must begin with `https://`, or `http://` when insecure transport is enabled.
- An empty `keys` array is an error, and so is a key set with more than 100 RSA keys or more than 100 EC keys.
- **Accepted signature algorithms:** `RS256`, `RS384`, `RS512`, `ES256`, `ES384`, `ES512`. Anything else — `HS*`, `PS*`, `EdDSA`, `none` — is rejected. Accepted JWK types are `RSA` and `EC` on curves `P-256`, `P-384` and `P-521`.
- **Key selection:** a set with exactly one key is used regardless of `kid` when the token has no `kid`, the key has no `kid`, or they match. Otherwise the key whose `kid` equals the token header's is used.
- **Caching:** key sets are cached in memory for **5 minutes**, keyed by the issuer URL plus the sorted thumbprint list. The cache is per-process — not shared between replicas, not persisted. Because the thumbprint list is part of the key, changing a provider's thumbprints invalidates its cached JWKS immediately rather than after the normal lifetime.
- **Deduplication:** concurrent fetches for the same cache key coalesce into a single outbound round trip.
- **Forced refresh:** an unrecognized `kid` triggers one refresh that bypasses the TTL, but at most once every **30 seconds** per key — otherwise anyone knowing a trusted issuer, audience and role ARN could force an outbound fetch per token, before any authentication. The timestamp is stamped before the fetch is attempted, so a slow or failing issuer is negatively cached too. Within that window the still-cached key set is returned unchanged, and with no cached key material at all the request fails closed.
- **SSRF-safe HTTP client:** both fetches use a client with an 8 second timeout, at most 5 redirects, a 1 MiB response body cap, and the same disallowed-address guard as the thumbprint fetch, applied per TCP connection so redirect targets are covered too. Redirects must remain HTTPS unless insecure transport allows HTTP. The private-endpoint flag waives the address check for every connection and redirect target, but DNS is still resolved once per connection and the selected IP is dialed directly. A non-200 response is an error.
- **Thumbprint pinning:** by default, if the provider has thumbprints, the top certificate of the presented chain is SHA-1 hashed and compared case-insensitively against each of them. On a match, that certificate becomes the **sole trust root** and the leaf must chain to it and match the requested hostname. When no thumbprint matches, ordinary hostname and system-CA verification applies. With insecure transport enabled, all of these checks are skipped, including thumbprint pinning.

### Token failure modes

| Cause | Code | HTTP | Message |
|---|---|---|---|
| Not a well-formed JWT | `InvalidIdentityToken` | 400 | `The ID Token provided is not a valid JWT. (You may see this error if you sent an Access Token)` |
| No usable `aud`; issuer matches no trust statement; condition failed; audience not in `ClientIDList`; signature invalid; missing `exp`; `nbf` in the future | `InvalidIdentityToken` | 400 | `The web identity token provided could not be validated. See the AssumeRoleWithWebIdentity documentation for requirements.` |
| Multi-valued `aud` with no `azp` | `InvalidIdentityToken` | 400 | `Token audience contains more than one audience while authorized party is not present` |
| Discovery document or JWKS could not be retrieved | `InvalidIdentityToken` | 400 | `Couldn't retrieve verification key from your identity provider,  please reference AssumeRoleWithWebIdentity documentation for requirements` |
| Missing `iat` or `sub` | `InvalidIdentityToken` | 400 | `Missing a required claim: iat.` / `Missing a required claim: sub.` |
| Expired | `ExpiredTokenException` | 400 | `Token expired: current date/time <now> must be before the expiration date/time <exp>` |
| Role not found, ARN mismatch, no resolvable federated principal, or an explicit trust `Deny` | `AccessDenied` | 403 | `Not authorized to perform sts:AssumeRoleWithWebIdentity` |
| Duration above the role's maximum | `ValidationError` | 400 | `The requested DurationSeconds exceeds the MaxSessionDuration set for this role.` |
| More than 1000 live sessions for the role | `Throttling` | 400 | `Rate exceeded.` |

`exp` and `nbf` are both evaluated with **5 minutes of clock-skew leeway**, so a token expired by less than five minutes is still accepted. `exp`, `iat` and `sub` are all required; `nbf` is optional.

The `AccessDenied` message is deliberately identical for "no such role", "the ARN does not match", "no federated principal resolves" and "a Deny matched" — the response never confirms whether the role exists.

---

## Session policies

The optional `Policy` parameter attaches an inline policy to the session itself. It uses **identity policy** grammar, not trust policy grammar: `Principal` is forbidden, `Action` and `Resource` are required in every statement, actions must be vendor-prefixed, and resources must be ARN-shaped or `*`. The maximum size is 2048 bytes — much smaller than the 131072-byte limit on a `PolicyDocument` parameter. Pass it as `--policy '{"Version":"2012-10-17",…}'` on the assume call.

An `Allow` must appear on **both** sides: the session policy can only narrow the role's permissions, never widen them. [Identity Policies](./IAM-Policies) has the full evaluation model.

Two properties of that intersection are specific to this gateway:

- A session policy filters **everything**, including permissions that came from a bucket policy rather than from the role. (With no role policy, a bucket policy granting `s3:GetObject` and `s3:PutObject`, and a session policy allowing only `s3:GetObject`, the Get succeeds and the Put is denied.)
- A policy document that cannot be parsed or that fails validation is treated as a `Deny` for the entire evaluation, not skipped — including a document that only *contains* an unrecognized condition operator in an unrelated statement. The session policy is stored with the session and applies for its whole lifetime; it cannot be changed afterwards.

---

## GetCallerIdentity

`GetCallerIdentity` is authenticated with SigV4 scoped to service `sts` and region `us-east-1`. It takes no parameters beyond `Action` and `Version=2011-06-15`, and it needs no identity-policy grant.

| Caller | `Arn` | `UserId` | `Account` |
|---|---|---|---|
| A session | `arn:aws:sts::000000000000:assumed-role/<RoleName>/<RoleSessionName>` | `<RoleId>:<RoleSessionName>` | `000000000000` |
| An IAM user | the user's stored ARN | the user's `AIDA…` ID | `000000000000` |
| Root | `arn:aws:iam::000000000000:root` | `000000000000` | `000000000000` |

It is the quickest way to confirm a freshly minted session works. An unauthenticated call returns `MissingAuthenticationToken`; an unknown or expired credential, or a session whose role was deleted, returns `InvalidClientTokenId` with HTTP 403.

---

## Session credential limits

| Property | Value |
|---|---|
| Access key form | `ASIA` followed by 17 characters from `ABCDEFGHIJKLMNOPQRSTUVWXYZ234567` |
| Secret access key | 40 characters (base64 of 30 random bytes) |
| Session token | Opaque base64url-encoded random bytes, normally generated from 128 bytes of randomness; optional padding up to 4096 encoded bytes |
| Lifetime | 900–43200 seconds, default 3600, capped by the role's `MaxSessionDuration` and by 3600 seconds for role chaining |
| Live sessions per role | 1000, then `Throttling` / `Rate exceeded.` |
| Session policy size | 2048 bytes |

Expired sessions stop resolving the moment they expire. With the file-backed store they are pruned whenever a new session is created; with the Vault store each session is written with a `delete_version_after` matching its expiration, so Vault reaps it.

Beyond expiry, a few sharp edges are worth knowing before you design around session credentials.

- **A session access key is not a usable identifier, but a session is nameable.** An `ASIA…` key is reported as nonexistent by the gateway's account resolution even while the session is live, so it can never be an ACL grantee or a bucket owner — those are access key IDs, see [Standalone IAM](./Standalone-IAM). A bucket policy names a session by ARN instead: `arn:aws:sts::000000000000:assumed-role/<RoleName>/<RoleSessionName>` covers exactly that one session, and the role's own ARN `arn:aws:iam::000000000000:role/<RoleName>` covers every session of the role — the only way to cover sessions that did not exist when the policy was written, since no wildcard is allowed inside an ARN. The role must exist; the session name is not checked for existence but must satisfy the `RoleSessionName` grammar. See [Bucket Policies](./Bucket-Policies) for the accepted principal forms.
- **Deleting the role invalidates its sessions.** IAM/STS returns HTTP 403 `InvalidClientTokenId`, including for `GetCallerIdentity` and `AssumeRole`. When the gateway next resolves the session, S3 returns HTTP 403 `InvalidAccessKeyId` for signed headers, presigned URLs and POST forms. A cached signing key can delay this on S3; see [IAM cache and debugging](./Global-Options#iam-cache-and-debugging). Recreating the role under the same name does not revive old sessions: the role ID and ARN must still match. A session already issued for a different role through chaining is not revoked by deleting the caller's original role.
- **There are no session tags.** `AssumeRoleWithWebIdentity` has no `Tags` or `TransitiveTagKeys` parameter, so `aws:PrincipalTag/<key>` for a session resolves to the **assumed role's** tags, for the session's whole lifetime.
- **Browser POST uploads need an explicit token condition.** A POST-Object form built with session credentials must include a matching `x-amz-security-token` condition in its policy document, or the upload is rejected. Only `file`, `policy`, `x-amz-signature` and `x-ignore-*` fields are exempt from policy coverage, because the POST signature covers **only** the base64 policy document — an uncovered token field would be entirely unbound, and anyone could swap in another session's token. AWS SDK POST presigners emit the condition; hand-written forms usually do not.
- **`AssumeRoleWithSAML`, `GetSessionToken` and `GetFederationToken` are unsupported.** Calling an unsupported STS action with a normal SDK yields `SignatureDoesNotMatch` / `Credential should be scoped to correct service: 'iam'.` with HTTP 400, because it falls through to the IAM authentication path.

---

## Worked example with GitHub Actions

This example mirrors the project's own live end-to-end test, so the shape is known to work against a real IdP. GitHub Actions is convenient here because it is a public, free OIDC issuer with a CA-issued certificate, reachable from inside any workflow run.

Register the provider with the `create-open-id-connect-provider` call from [Registering an OIDC provider](#registering-an-oidc-provider) — omitting `--thumbprint-list` lets the service fetch and verify GitHub's chain itself — then create the role with the trust policy from [A scoped trust policy](#a-scoped-trust-policy) and attach its S3 permissions with `put-role-policy`.

- Choose an audience of your own — `versitygw-ci` here — rather than GitHub's default audience, which is the repository owner's URL. A token minted for your own audience cannot be replayed against an unrelated cloud trust relationship that trusts the same repository.
- GitHub's `sub` claim differs by trigger: a push to `main` produces `repo:acme/backups:ref:refs/heads/main`, while a pull request produces `repo:acme/backups:pull_request`. Pin the exact form your workflow will produce.
- `permissions: id-token: write` is what makes GitHub inject `ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` into the job. Without it those variables are simply absent — and GitHub downgrades them to read-only for pull requests from forks no matter what the workflow asks for, which is the real security boundary.
- The ID token is a real bearer credential that GitHub does not scrub from logs, so never echo `$TOKEN` and never include a response body in an error message built around it.

> [!WARNING]
> Do not settle for `repo:acme/backups:*`. That wildcard grants the role to every workflow run in the repository, on every branch and for every trigger — including a run started from a branch someone pushed just to reach these credentials.

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - name: Exchange the OIDC token for S3 credentials
        run: |
          TOKEN=$(curl -sS \
            -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            -H "Accept: application/json; api-version=2.0" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=versitygw-ci" | jq -r .value)

          aws sts assume-role-with-web-identity \
            --endpoint-url https://iam.example.com:7070 --region us-east-1 \
            --role-arn arn:aws:iam::000000000000:role/gha-backups \
            --role-session-name "gha-${GITHUB_RUN_ID}" \
            --web-identity-token "$TOKEN" \
            --query Credentials --output json
```

Export the returned `AccessKeyId`, `SecretAccessKey` and `SessionToken` as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` for the steps that follow, masking the last two with `::add-mask::`. To confirm the exchange before wiring up any real S3 work, run `sts get-caller-identity` against the IAM endpoint; it should print `arn:aws:sts::000000000000:assumed-role/gha-backups/gha-<run id>`.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `OpenIdIdpCommunicationError: Could not connect to https://…` on create | The issuer is unreachable, resolves to a blocked address, or its certificate does not verify against the system trust store | For an intended internal IdP, enable `--oidc-allow-private-endpoints`; if it uses an internal CA, also supply `ThumbprintList` explicitly. Do not use insecure transport merely to bypass a certificate error |
| `ValidationError: … Value at 'thumbprintList' … Member must not be null` | `--disable-oidc-thumbprint-autofetch` is set and `ThumbprintList` was omitted | Compute the thumbprint with `openssl` and pass it, or unset the flag |
| `MalformedPolicyDocument: The trust policy trusts shared OpenID Connect provider … without a Condition scoping …` | The provider is on the shared-issuer list and the trust policy has no positive `StringEquals`/`StringLike`/`StringEqualsIgnoreCase` on its tenancy claim | Add the condition. A `StringLike` value of only wildcards does not count |
| `AccessDenied: Not authorized to perform sts:AssumeRoleWithWebIdentity` | The role does not exist, the `RoleArn` does not match the role's stored ARN exactly (a path difference counts), no federated principal resolves to a registered provider, or a `Deny` matched | Compare `RoleArn` against `GetRole`'s output character for character; confirm the provider ARN in the trust policy still exists with `ListOpenIDConnectProviders` |
| `InvalidIdentityToken: The web identity token provided could not be validated…` | Issuer mismatch, condition failure, audience not in `ClientIDList`, or a bad signature | Decode the token and compare `iss` to the registered URL exactly (scheme, case and trailing slash all matter), and the effective audience to `ClientIDList` |
| `InvalidIdentityToken: Couldn't retrieve verification key…` | The discovery document or JWKS could not be fetched: DNS, egress blocking, a blocked private address, a disallowed URL scheme, issuer mismatch, TLS/thumbprint failure, too many redirects, a response over 1 MiB, or over 100 keys of one type | Fetch the discovery URL from the IAM host and compare `issuer` exactly, including scheme and port. For an intended internal IdP, verify the endpoint-policy flags and egress policy; keep TLS verification enabled whenever possible |
| `InvalidAction: Could not find operation … for version …` | Wrong `Version`: IAM actions need `2010-05-08`, STS actions need `2011-06-15` | Use an SDK, or set `Version` correctly. A missing `Version` is reported as `NO_VERSION_SPECIFIED` |
| `InvalidAccessKeyId` from the S3 gateway with an `ASIA…` key | No session token was sent, the session expired, or its role was deleted or recreated | Set `AWS_SESSION_TOKEN`; if the session expired or its role changed, assume an existing role again |
| `InvalidToken: The provided token is malformed or otherwise invalid.` (HTTP 400) | The supplied session token does not match the live session | Check that `AWS_SESSION_TOKEN` belongs to the access key |
| `InvalidToken` for every request made with an `ASIA…` key | The S3 gateway is running a built-in IAM backend, not the standalone service — no other backend can mint or resolve a session | Session credentials require `--iam-standalone-endpoint`; see [Standalone IAM Setup](./Standalone-IAM-Setup) |
| A session returns `InvalidClientTokenId` (IAM/STS) or `InvalidAccessKeyId` (S3) after a role was deleted | The session no longer has a matching role ID and ARN | Assume an existing role again; recreating the old name does not revive the session |

---

## See Also

- [Standalone IAM Service](./Standalone-IAM)
- [Setup & Gateway Integration](./Standalone-IAM-Setup)
- [IAM API Reference](./IAM-API)
- [Identity Policies](./IAM-Policies)
- [Policy Conditions](./Policy-Conditions)
- [Bucket Policies](./Bucket-Policies)
- [Troubleshooting](./Troubleshooting)
