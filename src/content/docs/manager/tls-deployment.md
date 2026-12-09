---
title: TLS Deployment
description: How to run bilbycast-manager behind TLS — ACME / Let's Encrypt, file-based certs, and behind-proxy mode where a load balancer terminates TLS.
sidebar:
  order: 9
---

bilbycast-manager supports three TLS deployment modes. Pick the one that matches your environment:

| Mode | Who handles TLS | Best for |
|---|---|---|
| **ACME** (`direct` mode + `BILBYCAST_ACME_ENABLED=true`) | Manager — automatic Let's Encrypt | Public-internet manager with a stable DNS name |
| **File-based** (`direct` mode + `BILBYCAST_TLS_CERT`/`KEY`) | Manager — operator-supplied PEM files | Internal CAs, certbot-managed certs, hardware security modules |
| **Behind-proxy** (`BILBYCAST_TLS_MODE=behind_proxy`) | Load balancer / reverse proxy | Cloud deployments where the LB already terminates TLS |

All three modes serve the same ports and APIs — the only difference is *who* terminates TLS. Edge nodes always connect over `wss://` regardless of which mode you pick; plaintext `ws://` is rejected at the edge.

:::caution[You already have JWT_SECRET and MASTER_KEY]
This page assumes you've completed the [install guide](/manager/getting-started/) and already have a working `manager.env` with `BILBYCAST_JWT_SECRET` and `BILBYCAST_MASTER_KEY` in it. **Do not regenerate those values** when switching TLS modes — `BILBYCAST_MASTER_KEY` in particular decrypts every node secret, AI key, and tunnel key stored in your database, and there's no recovery path if it changes. The examples below show only the TLS-related env vars; keep your existing secrets as-is.
:::

## ACME / Let's Encrypt (recommended)

The simplest path for any manager that has a stable public DNS name. The manager handles certificate issuance, renewal, and hot-reload internally — no certbot, no cron jobs, no operator action required after initial setup.

### Setup

Two paths to enable ACME, same outcome:

- **Manager UI** (recommended for interactive installs). Settings → TLS / ACME → tick **Enable Let's Encrypt** → fill in **Domain** and **Contact email** → **Save**. On a manager that started with ACME on, the save orders a certificate at once, hot-reloads it when it lands, and you watch status flip from Requesting → Active in the UI. A manager that started without it (a fresh install on its self-signed certificate, for one) runs no renewal loop and has no port-80 listener yet: the save is kept, the status reads **Restart needed**, and the certificate is ordered at the next start (`sudo systemctl restart bilbycast-manager`). Up to manager v0.93.0 such a save answered *Certificate request initiated* and nothing followed until a restart.
- **Env vars** (declarative provisioning — Ansible / Terraform / Compose). Append to your existing `manager.env`, drop any prior file-based TLS lines, restart:

  ```bash
  sed -i '/^BILBYCAST_TLS_CERT=/d; /^BILBYCAST_TLS_KEY=/d' manager.env
  cat >> manager.env <<'EOF'
  BILBYCAST_ACME_ENABLED=true
  BILBYCAST_ACME_DOMAIN=manager.example.com
  BILBYCAST_ACME_EMAIL=ops@example.com
  # BILBYCAST_ACME_HTTP_PORT=80         # Default; only set if non-standard
  BILBYCAST_ACME_DIR=/var/lib/bilbycast-manager/acme
  EOF
  set -a; . ./manager.env; set +a
  sudo -E ./bilbycast-manager serve --config config/default.toml
  ```

The end-to-end flow (DNS pre-flight, port-80 reachability check, log lines that confirm issuance, staging vs production endpoints, UI vs env-var precedence) is documented in the install guide's [ACME walkthrough](/manager/getting-started/#acme--lets-encrypt-walkthrough).

Requirements:

- Port **80** must be reachable from the internet for the HTTP-01 challenge. Whenever ACME is enabled the manager binds this port **at startup and holds it for the life of the process** — one listener per address in `BILBYCAST_ACME_LISTEN_ADDRS` (default `0.0.0.0,[::]`), not a temporary listener raised for the duration of a challenge. Besides serving the challenge token, it redirects every other path (308 Permanent Redirect) to `https://<BILBYCAST_ACME_DOMAIN><path>`, so it doubles as a permanent HTTP→HTTPS redirector. Port 80 therefore cannot be shared with another service: a bind conflict is logged at boot (`ACME certificate requests will fail until 0.0.0.0:80 is available.`) and leaves ACME unable to issue or renew, but does **not** stop the manager.
- Port **8443** (or whatever `BILBYCAST_PORT` is set to) must be reachable for the actual HTTPS service.
- The DNS name in `BILBYCAST_ACME_DOMAIN` must resolve to the manager's public IP.

### Renewal and hot-reload

A renewal loop runs on a manager that starts in direct mode with ACME enabled. It checks the certificate once at start and then **every 12 hours**, and orders one from Let's Encrypt only when one of these holds:

- there is no certificate in the ACME state directory, or it does not read;
- the certificate there is the self-signed fallback the manager serves until its first issuance;
- it is not recorded as issued for the domain and Let's Encrypt directory (production or staging) configured now. The manager writes that record beside the certificate when it is issued, in `domain.issuance.json`, naming the certificate by its SHA-256, so a certificate with no record, or one replaced under its record (by hand, by an older release, or by another instance sharing the state directory), counts as issued for something else;
- it has **30 days or less** left;
- **Request Renewal** was pressed or the ACME settings were saved, which order one whatever the certificate. A press or save made while an order is already running is answered by that order rather than buying a second certificate straight after it.

Otherwise the certificate is kept. **A new cert is hot-reloaded without restarting the manager** — active WebSocket connections stay up, and new connections immediately use the new cert. The TLS page shows the certificate's real expiry, and the first check that keeps a good certificate clears an error an earlier one left.

Up to manager v0.93.0 the manager could read no certificate's expiry, so it ordered a new certificate at every start and every 12 hours. That spent Let's Encrypt's limit of five certificates a week for one domain within three days (sooner under restarts), and every node that pins the manager's certificate (`cert_fingerprint`) lost its link at each issue. The TLS card's **Expires** read *Unknown* for every certificate. Certificates from those releases carry no issuance record, so **the first start after upgrading orders one more**: re-pin `cert_fingerprint` on pinned nodes after it. From then on a pinned node needs a new pin only at each real issuance: once a certificate is within 30 days of its expiry, or when someone presses **Request Renewal** or saves the ACME settings.

Each check reads the ACME configuration in force at that moment, so a domain or staging change saved on the TLS page applies at once, without a restart; switching between staging and production creates a Let's Encrypt account on the new directory. The environment and the config file still outrank the page: a save names any setting they hold at another value, and a disable they override is refused with the reason. A manager that cannot read its ACME settings from the database skips the check and tries again a minute later rather than treating ACME as off, and one that cannot read them at startup refuses to start.

A failed order is retried after an hour, doubling to a day at most; **Request Renewal** or a save starts a check during that wait (up to v0.93.0 they did nothing until it ran out). The backoff lives in memory, so every start that finds no usable certificate orders once. It keeps retrying, at most a day apart, until an order succeeds, including after the certificate has expired.

Each issuance and each failed order raises a platform event in category **`tls`** — **Info** `ACME certificate renewed successfully`, **Warning** `ACME certificate request failed: <error>`. From v0.94.0 the manager writes it with no node and no group, so it shows on the Events page (the node column reads **Manager**), in the alarm badge's count and to the AI assistant of a SuperAdmin viewing all groups, and to nobody else; only a SuperAdmin acknowledges it. While an instance on a release before v0.94.0 is still live (an HA cluster mid-upgrade), an upgraded instance logs the event instead of writing it (`platform event not recorded while an instance on a release before 0.94.0 is live`), since that release cannot read a row with no node; a rolling upgrade from v0.93.0 does this to the renewal the first start of v0.94.0 orders with ACME on. Up to v0.93.0 these events were written against a node `system` that no `nodes` row carries, so the insert was refused and they reached only the process log. Settings → TLS / ACME (`/api/v1/settings/acme`) carries both either way. A certificate obtained whose in-process hot-reload then fails raises no event at all: the manager logs `Failed to hot-reload TLS certificate`, sets the ACME status to Error with the reason, and loads the certificate from disk at its next check.

### Backups

The ACME state — the account key, the issued cert and its key, and the issuance record `domain.issuance.json` — is stored in the ACME state directory (`BILBYCAST_ACME_DIR`, default `data/acme` under the working directory; the install guide pins it to `/var/lib/bilbycast-manager/acme`). Back this up if you don't want to re-issue from scratch after a manager rebuild, and restore the record with the certificate: a certificate without its record is ordered again at the next start. The Postgres cluster the manager points at via `BILBYCAST_DATABASE_URL` lives separately and is backed up on its own schedule.

## File-based certificates

Use this when:

- Your CA is internal (not Let's Encrypt).
- You're already using certbot or cert-manager and want to keep that workflow.
- You're behind an HSM or other key-storage mechanism that produces PEM files on disk.

### Setup

Replace the cert/key paths in your existing `manager.env` (and drop any ACME lines so they don't conflict), then restart the manager:

```bash
sed -i '/^BILBYCAST_TLS_CERT=/d; /^BILBYCAST_TLS_KEY=/d; /^BILBYCAST_ACME_/d' manager.env
cat >> manager.env <<'EOF'
BILBYCAST_TLS_CERT=/etc/bilbycast/manager.crt
BILBYCAST_TLS_KEY=/etc/bilbycast/manager.key
EOF

set -a; . ./manager.env; set +a
./bilbycast-manager serve --config config/default.toml
```

Both files must exist and be readable by the manager process. The manager validates them at startup and refuses to start if they're missing or unreadable.

:::caution[`BILBYCAST_TLS_CERT` and `BILBYCAST_TLS_KEY` travel together]
Set both or neither. With only one present the manager bails at startup:

```text
BILBYCAST_TLS_CERT and BILBYCAST_TLS_KEY must be set together — set both,
or neither and use the [tls] block in the config file.
```

The half-override is what this refuses: an env cert paired with the key from the config file's `[tls]` block is two different certificate pairs mixed into one listener, and the failure surfaces as a TLS handshake error rather than as the config mistake it is.
:::

:::caution[The key file's PEM header must match the key under it]
The manager takes the key's type from its PEM header: `BEGIN PRIVATE KEY` is PKCS#8, `BEGIN RSA PRIVATE KEY` is PKCS#1, `BEGIN EC PRIVATE KEY` is SEC1. A key under a header naming another encoding — a PKCS#8 key under `BEGIN RSA PRIVATE KEY`, say — loaded on v0.92.0 and stops `serve` at startup on the releases after it:

```text
Failed to load TLS cert/key: unexpected error: failed to parse private key as RSA, ECDSA, or EdDSA
```

Only a key you supply (`BILBYCAST_TLS_KEY` or `[tls].key_path`) can be affected: the keys the manager writes itself — for `init`, for ACME, and for the self-signed certificate it serves while ACME requests one — are all PKCS#8 under `BEGIN PRIVATE KEY`. To be sure before upgrading, rewrite yours as PKCS#8 under `BEGIN PRIVATE KEY` — it is the same key, so this is harmless for one that was already right:

```bash
openssl pkey -in server.key -out server-pkcs8.key
```

That reads a PKCS#8 key under any of the three headers, and an RSA or EC key under its own. If it cannot read the key, the file holds an RSA (PKCS#1) or EC (SEC1) key under another type's header, typically `BEGIN PRIVATE KEY`. Give it back its own header as you convert it: try the RSA line, and if that fails too, the EC one. A wrong guess fails and writes nothing.

```bash
sed -E 's/^-----(BEGIN|END) .*PRIVATE KEY-----/-----\1 RSA PRIVATE KEY-----/' server.key | openssl pkey -out server-pkcs8.key
sed -E 's/^-----(BEGIN|END) .*PRIVATE KEY-----/-----\1 EC PRIVATE KEY-----/' server.key | openssl pkey -out server-pkcs8.key
```

Then use the new file where the old key was named — in `[tls].key_path` if the key is set in the config file, in `BILBYCAST_TLS_KEY` if it is set in the environment — or copy it over the old file. Keep the key where it was set: on an install whose cert and key are in the `[tls]` block, setting `BILBYCAST_TLS_KEY` alone stops `serve`, because the two must be set together (above). `openssl` writes the new file readable by its owner only; copying it over the old file keeps that file's owner and mode.
:::

### Renewal

bilbycast-manager **does not** watch the cert file for changes in this mode (yet). When you renew the cert, restart the manager process — for example, via your certbot deploy hook:

```bash
# /etc/letsencrypt/renewal-hooks/deploy/bilbycast-manager.sh
#!/bin/bash
systemctl restart bilbycast-manager
```

Active WebSocket connections will reconnect after the restart.

## Behind-proxy mode

Use this when a load balancer, reverse proxy, or service mesh is already terminating TLS for you and the manager just needs to listen on plain HTTP. Common in cloud deployments (AWS ALB, GCP HTTPS LB, nginx, Traefik, Envoy, etc.).

:::note[Remote upload throughput]
Behind-proxy mode also offloads the browser-leg TLS crypto from the manager process to the load balancer. Media-library uploads are proxied through the manager (browser → manager → node), so this is the operator-traffic the manager would otherwise decrypt itself. If operators reach the manager over an **overlay VPN** (Tailscale, WireGuard), that VPN's per-packet crypto is separate and single-core-bound (WireGuard's single-flow ceiling) — see the [host-sizing note](/manager/getting-started/#going-further) in the install guide.
:::

### Setup

Drop every TLS-related line from your existing `manager.env` and add the behind-proxy switch + plain-HTTP port, then restart:

```bash
sed -i '/^BILBYCAST_TLS_CERT=/d; /^BILBYCAST_TLS_KEY=/d; /^BILBYCAST_ACME_/d' manager.env
cat >> manager.env <<'EOF'
BILBYCAST_TLS_MODE=behind_proxy
BILBYCAST_PORT=8080
EOF

set -a; . ./manager.env; set +a
./bilbycast-manager serve --config config/default.toml
```

The manager listens on plain HTTP. Your proxy is responsible for:

1. Terminating TLS with whatever cert the proxy uses.
2. Forwarding `wss://` upgrades correctly (the `Upgrade` and `Connection` headers must be passed through).
3. Setting `X-Forwarded-Proto: https` so the manager knows the original request was HTTPS (used for cookie `Secure` flag enforcement).
4. **Not** modifying the auth payload on the WebSocket upgrade.
5. Stripping any inbound `X-Forwarded-For` before adding its own — see below.

### Client IP behind the proxy

**The manager does not believe `X-Forwarded-For` by default.** Behind a proxy that means every request looks like it came from the load balancer: the audit log records the LB's address for every login, and per-IP login rate limiting puts every operator in one bucket, where one attacker's failed attempts lock out everybody else.

Turn it on with the trust switch, and name the proxies whose header you're trusting:

```bash
cat >> manager.env <<'EOF'
BILBYCAST_TRUST_PROXY_HEADER=1
BILBYCAST_TRUSTED_PROXIES=10.0.0.0/8
EOF
```

`BILBYCAST_TRUSTED_PROXIES` is a comma-separated CIDR allowlist of hops the manager treats as its own infrastructure. Client-IP resolution walks the `X-Forwarded-For` chain **right to left** and returns the first address that falls outside every listed range; if the whole chain is trusted (or the header is absent) it falls back to the socket peer. Default when unset: `127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,fc00::/7` — narrow it to your LB's subnet.

:::caution[Only enable this behind a proxy that strips inbound XFF]
`X-Forwarded-For` is a client-supplied header. If your proxy appends to whatever the client sent instead of replacing it, a client can prepend an address of its choosing and pick its own rate-limit bucket and audit-log identity. The nginx example below is safe because `$proxy_add_x_forwarded_for` appends the real peer as the rightmost entry, which is where the walk starts — but the manager must also be unreachable except through the LB, or a direct connection sets the header unopposed.
:::

Both settings have a TOML home for deployments that provision config files rather than environment:

```toml
[security]
trust_proxy_header = true
trusted_proxies = "10.0.0.0/8"
```

Environment wins over the file when both are set. `[security]` is deliberately **file-only** — it is not a row in the settings table and not editable from **Settings → Advanced** like the operational tunables there. These two fields decide whose `X-Forwarded-For` this instance believes, and therefore whose IP drives the login rate-limit bucket and the audit log; a write to the database must not be able to widen that.

### nginx example

```nginx
upstream bilbycast_manager {
  server 127.0.0.1:8080;
}

server {
  listen 443 ssl http2;
  server_name manager.example.com;

  ssl_certificate     /etc/letsencrypt/live/manager.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/manager.example.com/privkey.pem;

  location / {
    proxy_pass http://bilbycast_manager;
    proxy_http_version 1.1;
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        "upgrade";
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout                 3600s;
  }
}
```

The long `proxy_read_timeout` is important: WebSocket connections are long-lived and shouldn't be killed by the proxy mid-session.

## Self-signed certs in development

Self-signed certs are supported in **direct** mode for development only. When the manager detects it is serving a self-signed cert, the UI shows a banner warning operators and linking to **Settings → TLS** so they can replace it.

Edge nodes connecting to a self-signed manager need to explicitly opt in:

```json
// edge config.json
{
  "manager": {
    "urls": ["wss://manager.example.com"],
    "accept_self_signed_cert": true
  }
}
```

And the edge process needs the `BILBYCAST_ALLOW_INSECURE=1` env var set, otherwise the config is rejected at load time. This is a deliberate safety guard against accidentally shipping self-signed mode to production.

**Better than self-signed in dev**: use cert pinning. Set `accept_self_signed_cert: false` and provide `cert_fingerprint` (the SHA-256 fingerprint of the manager's cert) on the edge side. The edge will validate the exact cert without trusting the system CA store.

## Security headers

All three modes serve the same three headers on every response. HSTS is the exception — it is `direct` mode only:

| Header | Value | Modes |
|---|---|---|
| `X-Content-Type-Options` | `nosniff` | All |
| `X-Frame-Options` | `DENY` | All |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'self'; frame-ancestors 'none'; form-action 'self'; base-uri 'self'; report-uri /api/v1/csp-report` — **enforcing**, not report-only | All |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` | **`direct` only** — not sent when `BILBYCAST_TLS_MODE=behind_proxy` |

In behind-proxy mode the proxy **must** add HSTS itself: the manager sends none in this mode, on the assumption that the load balancer terminating TLS owns that header for every response it serves.

## Migration between modes

You can switch between modes by changing env vars and restarting the manager. The data directory and the Postgres database the manager points at are mode-independent — only the listener configuration changes. Edge nodes will automatically reconnect after the manager restart and continue using their existing credentials.

## Choosing a mode

| If... | Use |
|---|---|
| You have a public DNS name and don't want to think about renewal | **ACME** |
| You already manage certs with certbot, cert-manager, or an HSM | **File-based** |
| You're deploying in a cloud with an existing load balancer | **Behind-proxy** |
| You're running locally for development | Self-signed (`direct` mode without `BILBYCAST_TLS_CERT`) |
