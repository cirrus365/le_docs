---
title: Immich + Authelia OIDC on Fedora with Tailscale Funnel
description: Put MFA in front of Immich using Authelia as an OpenID Connect provider, with both services published over Tailscale Funnel and no ports opened on the router.
weight: 10
categories: [tutorial]
tags: [fedora, linux, immich, authelia, oidc, tailscale, docker, self-hosting, security, mfa]
---

## Overview

A complete walkthrough for putting MFA in front of Immich using Authelia as an
OpenID Connect provider, with both services published over Tailscale Funnel and no
ports opened on the router.

**Stack:** Immich (photos) · Authelia 4.39 (OIDC provider + MFA) · Tailscale Funnel
(publishing) · Docker Compose

**Target host:** Fedora · **Hostnames:** `photos.example.ts.net` (Immich) and
`auth.example.ts.net` (Authelia)

{{% callout note %}}
The two Tailscale hostnames in this guide are placeholders — substitute your own
tailnet names throughout.
{{% /callout %}}

### What you end up with

Two independent stacks. Immich keeps its own Funnel and stays on `127.0.0.1:2283`;
Authelia runs in a second stack with its own Tailscale sidecar and its own hostname,
and Funnel forwards to `127.0.0.1:9091` inside that sidecar's network namespace.
Nothing on 9091 is published on the host. Authelia holds a local users file, SQLite
storage, and in-memory sessions, so there is no LDAP or Redis to run.

{{% callout warning %}}
Keeping the two hostnames separate matters: browser cookies are not isolated by
port, so a second port on the Immich hostname would let the Authelia session cookie
collide with Immich's.
{{% /callout %}}

## 1. Prerequisites

- Docker and the Compose plugin on the host.
- A Tailscale tailnet with Funnel enabled in the ACL policy.
- Immich already reachable over its own Funnel.
- A working Immich admin account, because you will link OAuth to it rather than
  create a new user.

## 2. Authelia stack with a Tailscale sidecar

Create `~/authelia-app` and a `docker-compose.yml` there. The sidecar holds the
Tailscale state in a named volume and gets its own node name; Authelia joins that
namespace with `network_mode: service:tailscale`, so both share `127.0.0.1`.

```yaml
name: immich-auth

services:
  tailscale:
    image: tailscale/tailscale:stable
    container_name: immich-auth-tailscale-1
    hostname: authelia-node
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_USERSPACE=false
    volumes:
      - tailscale-state:/var/lib/tailscale
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - NET_ADMIN
      - NET_RAW
    restart: unless-stopped

  authelia:
    image: authelia/authelia:4.39.28
    container_name: immich-auth-authelia-1
    network_mode: service:tailscale
    volumes:
      - ./config:/config
    environment:
      - TZ=Etc/UTC
    depends_on:
      - tailscale
    restart: unless-stopped

volumes:
  tailscale-state:
```

Bring it up, then authenticate the sidecar and start Funnel from inside it:

```shell
cd ~/authelia-app
docker compose up -d
docker compose exec tailscale tailscale up --authkey "$TS_AUTHKEY" --hostname authelia-node
docker compose exec tailscale tailscale funnel --bg --https=443 http://127.0.0.1:9091
docker compose exec tailscale tailscale funnel status
```

The status output should show `https://auth.example.ts.net` with `/` proxy
`http://127.0.0.1:9091`. If Funnel is not enabled on your tailnet, the command fails
and tells you so — enable it in the Tailscale admin console first.

## 3. Authelia configuration

Create `config/configuration.yml`. The pieces that matter for this integration are
the session cookie domain, the access control rule, the storage path, the filesystem
notifier, and the OIDC block.

```yaml
theme: auto
default_redirection_url: 'https://auth.example.ts.net'

server:
  address: 'tcp://127.0.0.1:9091'

log:
  level: info

totp:
  issuer: authelia.example.ts.net

authentication_backend:
  file:
    path: /config/users.yml

access_control:
  default_policy: deny
  rules:
    - domain: auth.example.ts.net
      policy: two_factor

session:
  cookies:
    - domain: auth.example.ts.net
      authelia_url: 'https://auth.example.ts.net'
      default_redirection_url: 'https://auth.example.ts.net'

storage:
  local:
    path: /config/db.sqlite3

notifier:
  filesystem:
    filename: /config/notification.txt

identity_providers:
  oidc:
    jwks:
      - algorithm: RS256
        key: {{ secret "/config/secrets/oidc-rsa.pem" | mindent 10 "|" | msquote }}
    clients:
      - client_id: immich
        client_name: Immich
        client_secret: 'REPLACE_WITH_PBKDF2_DIGEST'
        public: false
        authorization_policy: two_factor
        require_pkce: true
        pkce_challenge_method: S256
        redirect_uris:
          - 'https://photos.example.ts.net/auth/login'
          - 'https://photos.example.ts.net/user-settings'
          - 'app.immich:///oauth-callback'
        scopes: [openid, profile, email]
        response_types: [code]
        grant_types: [authorization_code]
        access_token_signed_response_alg: none
        userinfo_signed_response_alg: none
        token_endpoint_auth_method: client_secret_basic
```

Generate the signing key and lock down permissions:

```shell
mkdir -p config/secrets
openssl genrsa -out config/secrets/oidc-rsa.pem 4096
chmod 600 config/secrets/oidc-rsa.pem
```

{{% callout note %}}
The redirect URIs point at the Immich hostname, not the Authelia one, plus the
custom scheme for the mobile app.
{{% /callout %}}

## 4. The user file, and the hash trap

`config/users.yml` needs an Argon2id digest, not a password. Generate it and paste
the whole `$argon2id$...` string:

```shell
docker run --rm authelia/authelia:4.39.28 \
  authelia crypto hash generate argon2 --password 'your-password'
```

```yaml
users:
  youruser:
    displayname: 'Your Name'
    password: '$argon2id$v=19$m=65536,t=3,p=4$...'
    email: 'you@example.com'
```

Use the email that already exists on your Immich admin account.

{{% callout warning %}}
A malformed or truncated digest does not fail loudly at startup in an obvious way —
Authelia exits with `error decoding the authentication database: ... the digest
doesn't begin with the delimiter '$'`, and every request through Funnel returns 502.
If you see a 502 on the discovery endpoint, check the container state and logs
before touching Funnel:

```shell
docker compose ps -a
docker compose logs --tail=80 authelia
```
{{% /callout %}}

## 5. The client secret, and the second hash trap

Authelia stores a PBKDF2 digest of the client secret; Immich needs the plaintext.
Generate both in one go so they cannot drift apart:

```shell
docker run --rm authelia/authelia:4.39.28 \
  authelia crypto hash generate pbkdf2 --variant sha512 \
  --random --random.length 72 --random.charset rfc3986
```

The output gives a **Random Password** and a **Digest**. Put the digest in
`client_secret:` in `configuration.yml`, keeping the single quotes, and the random
password in Immich. Verify the pair before restarting:

```shell
docker run --rm authelia/authelia:4.39.28 \
  authelia crypto hash validate '<digest>' --password '<random-password>'
```

It must report that the password matches the digest. Then:

```shell
docker compose restart authelia
curl -sS -o /dev/null -w 'Discovery HTTP %{http_code}\n' \
  https://auth.example.ts.net/.well-known/openid-configuration
```

You want HTTP 200 and a JSON body whose issuer matches your Authelia URL exactly.

## 6. Point Immich at Authelia

In Immich, go to **Administration → Settings → OAuth** and set:

| Setting | Value |
| --- | --- |
| Enabled | on |
| Issuer URL | `https://auth.example.ts.net` |
| Client ID | `immich` |
| Client Secret | the Random Password from step 5 |
| Token Endpoint Auth Method | `client_secret_basic` |
| Scope | `openid profile email` |
| ID Token Signed Response Alg | RS256 |
| Userinfo Signed Response Alg | none |
| Auto Register / Auto Launch | off while testing |

{{% callout warning %}}
The auth method must match `token_endpoint_auth_method` in Authelia. Immich defaults
to `client_secret_post` while the Authelia guide uses `client_secret_basic`, and a
mismatch produces a `401 invalid_client` at the token endpoint that looks exactly
like a wrong secret.
{{% /callout %}}

{{% callout note %}}
If the Issuer URL field refuses to save with `Issuer URL must be an empty string or
a (Immich Server Error)`, the value is malformed rather than unreachable — a missing
`https://`, a trailing space from a terminal copy, or the curl command pasted in
alongside the URL.
{{% /callout %}}

## 7. Enrol a second factor

The `two_factor` policy blocks the first login until a factor exists. Open
`https://auth.example.ts.net`, sign in with the password, and click **ADD** under
One-Time Password. Authelia asks you to verify your identity first; with the
filesystem notifier no email is sent, so read the code from the file:

```shell
docker compose exec authelia cat /config/notification.txt
```

The file only exists after a code has been sent. If it is missing, confirm the path
matches `notifier.filesystem.filename` and check
`docker compose logs --since=5m authelia`. Scan the QR code, enter the six-digit
code, and store the backup option somewhere you will still have it if the phone is
lost.

## 8. Link and verify before you lock the door

While signed in to your existing Immich admin account, open **User Settings** and
link OAuth there. Then test in a private browser window: choose the OAuth button,
complete password plus TOTP at Authelia, and confirm you land back on the same
Immich account. Repeat in the mobile app against the same server URL.

Only after both pass should you disable password login. Until then, leave it on.

## 9. Disable password login, and keep a way back in

In the UI, **Administration → Settings → Authentication → Password Authentication
off**. Or from the CLI:

```shell
cd ~/immich-app
docker compose exec -T immich-server immich-admin disable-password-login
```

This blocks password login for everyone including the admin, and it does not affect
existing sessions — only new logins. Your break-glass path, which works over SSH
even when the web UI is unreachable:

```shell
cd ~/immich-app
docker compose exec -T immich-server immich-admin enable-password-login
docker compose exec -T immich-server immich-admin reset-admin-password
```

Disabling does not wipe the stored password hash, so re-enabling restores the old
password. After the switch, sign fully out of the web UI and back in through
Authelia to prove OAuth is the only path, and confirm the mobile app still syncs.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| 502 on `/.well-known/openid-configuration` | Authelia is crash-looping, usually a bad password hash in `users.yml` | `docker compose ps -a` and `docker compose logs authelia`, then regenerate the Argon2 digest |
| `invalid format: the digest doesn't begin with the delimiter '$'` | Hash truncated or quotes stripped when pasted | Regenerate and paste the full `$argon2id$...` string inside single quotes |
| `Issuer URL must be an empty string or a ...` | Malformed URL in Immich | Exactly `https://auth.example.ts.net`, no spaces, no trailing slash |
| `Failed to finish oauth in the browser` | Generic wrapper; the real error is in the Immich log | `docker compose logs --since=10m immich-server` |
| `invalid_client` / `provided client secret did not match` | Digest and plaintext are not a pair, or the auth method differs | Regenerate with the PBKDF2 command, validate, restart Authelia, re-enter the secret in Immich |
| 408 timeout in Authelia logs | Idle local connection, not part of the OAuth flow | Ignore |
| OAuth works on web but not mobile | `app.immich:///oauth-callback` missing from `redirect_uris` | Add it, restart Authelia; if the scheme is rejected, use Immich's Mobile Redirect URI Override with `/api/oauth/mobile-redirect` |

Two habits prevent most of these: always start a fresh OAuth attempt in a private
window rather than refreshing a failed callback, and never paste a `$pbkdf2-...`
digest into Immich's secret field.
