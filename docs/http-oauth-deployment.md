# Deploying `bridge-mcp` over Streamable HTTP with OAuth (and Gemini / Legacy Clients)

This guide captures the real-world gotchas encountered when deploying `bridge-mcp`
(`serve-http`) behind nginx with OAuth 2.0/2.1 and connecting both modern
(`2026-07-28`) and legacy (`2025-11-25`..`2024-11-05`) MCP clients such as Gemini
custom Connected Apps.

---

## 1. Architecture

```text
MCP Client (Gemini / 2025-11-25 / 2026-07-28)
   │  HTTPS (TLS 1.2/1.3)
   ▼
nginx (<your-domain>)
   ├── /mcp                                  ──► 127.0.0.1:8782 (bridge-mcp serve-http)
   ├── /.well-known/mcp.json                 ──► 127.0.0.1:8782
   ├── /.well-known/oauth-protected-resource ──► 127.0.0.1:8782
   ├── /.well-known/oauth-authorization-server ─► static JSON with public HTTPS URLs
   ├── /oauth/authorize                      ──► 127.0.0.1:8783 (your OAuth AS / consent)
   └── /oauth/token                          ──► 127.0.0.1:8783 (your OAuth AS / token)
                                                       │
                                      bridge-mcp ──► SSH (127.0.0.1:22 or remote host)
```

`bridge-mcp` is an **OAuth Resource Server only** — it does **not** serve
`/oauth/authorize` or `/oauth/token`. You must run an external Authorization
Server (or a small local OAuth 2.0/2.1 issuer) that signs asymmetric JWTs.

---

## 2. Build Gotchas

- **Toolchain:** requires Rust `1.99+` (pinned in `rust-toolchain.toml`).
- **Feature flag:** HTTP transport is NOT in default features — build with
  `--features full`:
  ```bash
  RUSTUP_TOOLCHAIN=stable cargo build --release --features full
  ```
- **Memory & CPU:** `[profile.release]` uses `lto = true` and `codegen-units = 1`.
  Peak compiler memory can exceed 6 GiB and full builds take ~15 minutes. Avoid
  compiling on small (`<= 4 GiB`, no-swap) target VMs; build on a dedicated build
  host with the same architecture (e.g. `aarch64` glibc `<=` target glibc) and
  ship only the stripped binary.
- **No prebuilt releases** are included in this repo by default.

---

## 3. Config Gotchas (`config.yaml`)

1. **Strict schema & permissions:**
   - `config.yaml` uses `deny_unknown_fields` and must be `chmod 600` (no
     group-write or world access).
   - Every SSH private key file must also be `chmod 600` (or `0400`).
2. **Mixed key casing (`snake_case` vs `camelCase`):**
   - `http:` fields are **`snake_case`**: `bind`, `max_body_size`,
     `allowed_origins`, `allow_unsafe_bind`.
   - `http.oauth:` and `staticKeys` entries are **`camelCase`**:
     `enabled`, `issuer`, `audience`, `clientId`, `requiredScopes`,
     `staticKeys: [{ kid, publicKeyPem }]`.
3. **Only asymmetric static keys work today:**
   - Accepted JWT algorithms: `RS256/384/512`, `PS256/384/512`, `ES256/384`.
   - **`HS*` (HMAC), `none`, and `Ed25519` (`EdDSA`) are rejected.**
   - **`jwks_uri` HTTP fetching is not wired yet** — the server fails closed at
     boot unless `staticKeys` is populated.
   - Required JWT claims: `exp`, `sub`, `iss`, `aud` (plus `kid` header and
     `requiredScopes` in `scope`).
4. **Destructive tools (`ssh_exec`) over HTTP:**
   - By default `security.require_elicitation_on_destructive: true`, which
     **unconditionally refuses** `ssh_exec` and other destructive tools over HTTP
     (HTTP has no elicitation round trip).
   - Setting `require_elicitation_on_destructive: false` is **rejected at boot**
     unless `http.oauth.enabled: true`.
   - Default `security.mode: standard` with an empty `whitelist` still blocks all
     `ssh_exec` commands. Use a strict anchored `whitelist` (recommended) or
     explicitly set `mode: permissive`.
5. **Tools intentionally disabled over HTTP:**
   - Local file tools (`ssh_upload`, `ssh_download`, `ssh_sync`, `save_output`,
     etc.) and local port-forward tools are refused on the HTTP transport.
6. **Hard-coded 30-second HTTP timeout:**
   - `REQUEST_TIMEOUT` in `src/mcp/transport/http.rs` is currently `30s` and
     returns HTTP `408` for longer requests. Raise it before building if your
     commands run longer.
7. **Loopback SSH host setup:**
   - `bridge-mcp` always executes via SSH (even for the local machine).
   - Populate `known_hosts` first because `host_key_verification: strict` is the
     default.
   - Restrict loopback keys in `authorized_keys`:
     ```text
     from="127.0.0.1,::1",no-agent-forwarding,no-X11-forwarding ssh-ed25519 AAAA... bridge-mcp-loopback
     ```

### Minimal `config.yaml` example

```yaml
hosts:
  my-host:
    hostname: 127.0.0.1
    port: 22
    user: root # prefer a least-privilege user where possible
    host_key_verification: strict
    auth:
      type: key
      path: /etc/bridge-mcp/id_ed25519

security:
  mode: standard # or `permissive` (blacklist-only) if unrestricted exec is intended
  require_elicitation_on_destructive: false # required for ssh_exec over HTTP (needs OAuth)
  whitelist:
    - '^(uptime|hostname|whoami|id|df -h|free -m)$'

http:
  bind: "127.0.0.1:8782"
  max_body_size: 1048576
  allowed_origins:
    - "https://<your-domain>"
    - "http://127.0.0.1:8782"
    - "http://localhost:8782"
  oauth:
    enabled: true
    issuer: "https://<your-domain>"
    audience: "https://<your-domain>/mcp"
    clientId: "<client-id>"
    requiredScopes:
      - "mcp:tools:execute"
    staticKeys:
      - kid: "<key-id>"
        publicKeyPem: |
          -----BEGIN PUBLIC KEY-----
          ...
          -----END PUBLIC KEY-----
```

---

## 4. OAuth Gotchas (especially for Gemini)

1. **`client_credentials` alone is rejected by Gemini:**
   - Gemini custom Connected Apps requires **OAuth 2.0/2.1 Authorization Code +
     PKCE (`S256`)** (plus `refresh_token` is strongly recommended so connections
     stay alive past the 1-hour access-token TTL).
   - You must implement:
     - `GET /oauth/authorize` (interactive consent/authentication page)
     - `POST /oauth/authorize` (verify operator, issue single-use short-lived
       auth code, `303 See Other` redirect to exact allowlisted `redirect_uri`)
     - `POST /oauth/token` (`grant_type=authorization_code` verifying PKCE
       `S256`, `grant_type=refresh_token`, and optionally `client_credentials`).
2. **CSP `form-action` silently breaks redirects in Chrome:**
   - Do **not** set `Content-Security-Policy: ... form-action 'self'` (or even
     just the first redirect host like `https://oauth-redirect.googleusercontent.com`)
     on `/oauth/authorize`.
   - Chrome enforces `form-action` across the **entire redirect chain**, so the
     second hop (`oauth-redirect.googleusercontent.com` → `gemini.google.com`)
     gets silently blocked and the button appears to do nothing.
   - Fix: omit `form-action` from CSP (e.g.
     `default-src 'none'; style-src 'unsafe-inline'`) and return `303 See Other`
     after `POST /oauth/authorize`. The server still enforces the exact
     `redirect_uri` allowlist.
3. **Never confuse `refresh_token` with `access_token`:**
   - If using stateless signed JWT refresh tokens, give them a distinct `aud`
     (e.g. `https://<your-domain>/oauth/token`) and `typ: "refresh+jwt"` so
     `bridge-mcp` cannot accept a refresh token at `/mcp`.
4. **Always allowlist exact `redirect_uri` values** (never wildcards or prefix
   matches).

---

## 5. Reverse Proxy (nginx) Gotchas

`bridge-mcp` builds its `WWW-Authenticate` `resource_metadata` header and
`/.well-known/oauth-authorization-server` `token_endpoint` from `http.bind`
(e.g. `http://127.0.0.1:8782/...`). Behind a reverse proxy, auto-discovering
clients will try to connect to `127.0.0.1:8782` unless nginx rewrites both!

```nginx
map $upstream_http_www_authenticate $mcp_www_auth {
    default $upstream_http_www_authenticate;
    "~^(.*)http://127\.0\.0\.1:8782/(.*)$" "$1https://<your-domain>/$2";
}

server {
    listen 443 ssl;
    http2 on;
    server_name <your-domain>;

    # ... TLS config ...

    location = /mcp {
        client_max_body_size 1m;
        proxy_pass http://127.0.0.1:8782;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
        proxy_hide_header WWW-Authenticate;
        add_header WWW-Authenticate $mcp_www_auth always;
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 120s;
    }

    location = /.well-known/oauth-protected-resource {
        proxy_pass http://127.0.0.1:8782;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
    }

    location = /.well-known/mcp.json {
        proxy_pass http://127.0.0.1:8782;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
    }

    location = /.well-known/oauth-authorization-server {
        default_type application/json;
        add_header Cache-Control "no-store" always;
        return 200 '{"issuer":"https://<your-domain>","authorization_endpoint":"https://<your-domain>/oauth/authorize","token_endpoint":"https://<your-domain>/oauth/token","scopes_supported":["mcp:tools:read","mcp:tools:execute","mcp:resources:read","mcp:admin"],"response_types_supported":["code"],"grant_types_supported":["authorization_code","refresh_token","client_credentials"],"code_challenge_methods_supported":["S256"],"token_endpoint_auth_methods_supported":["client_secret_basic","client_secret_post"]}';
    }

    location = /oauth/authorize {
        limit_except GET POST { deny all; }
        proxy_pass http://127.0.0.1:8783;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
    }

    location = /oauth/token {
        limit_except POST { deny all; }
        proxy_pass http://127.0.0.1:8783;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

---

## 6. Dual-Protocol Compatibility (`2026-07-28` + `2025-11-25`)

Streamable HTTP in `src/mcp/transport/http.rs` accepts both:

- **MCP `2026-07-28`** (native, passed straight through untouched).
- **Legacy MCP (`2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`)**:
  - `initialize` → `200` with negotiated revision, capabilities, `serverInfo`, and
    `Mcp-Session-Id`.
  - `notifications/*` (including `notifications/initialized`) → `202`.
  - `ping` → `200` `{}`.
  - `DELETE /mcp` → `204`.
  - Other RPC calls (`tools/list`, `tools/call`, etc.) → transparently injects
    `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `Accept`, and
    `params._meta`, runs through `oauth_middleware` → `rmcp` → `BridgeHandler`,
    and strips `2026-07-28`-only `resultType` and `cache` keys from `result`.

**Security boundary:** `oauth_middleware` and `origin_guard` run **before** the
compatibility layer on every request, including legacy `initialize`, `ping`,
`DELETE /mcp`, and tool calls.

---

## 7. Verification Checklist

1. `bridge-mcp --config /etc/bridge-mcp/config.yaml validate` succeeds.
2. `POST /mcp` without a token returns `401` with `WWW-Authenticate` pointing
   to `https://<your-domain>/.well-known/oauth-protected-resource` (not `127.0.0.1`).
3. `GET /.well-known/oauth-authorization-server` returns public `https://` URLs,
   `response_types_supported: ["code"]`, `grant_types_supported` with
   `authorization_code`, and `code_challenge_methods_supported: ["S256"]`.
4. Full PKCE flow works end-to-end: bad `redirect_uri` → `400`, wrong secret →
   `401`, wrong `code_verifier` → `400`, code replay → `400`, valid exchange →
   `200` (`access_token` + `refresh_token`), refresh → `200`.
5. Legacy `2025-11-25` handshake (`initialize` → `notifications/initialized` →
   `tools/list` → `tools/call`) returns `200` without `resultType`/`cache`.
6. Modern `2026-07-28` `server/discover` still returns `200`.
