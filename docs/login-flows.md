# Login flows: TeacherGradeBookReports

`AUTH=password` (accounts with optional TOTP) or `AUTH=oidc` (board single sign-on). Edge SSO is an extra door into OIDC mode.

| Flow | What it is here |
|---|---|
| Password | `AUTH=password`: hashed passwords, rate-limited, CSRF-protected sessions. |
| TOTP | Optional 2-step code (TOTP) on password accounts: `/login/verify`. |
| OpenID Connect | The app is its own OIDC client. Routes: `GET /login/oidc`, `GET /login/oidc/callback`. |
| **Edge SSO** | The front door signs the person in and hands the app a signed Google ID token. Route: `GET /login/edge`. |

## The flows

### Password
```mermaid
sequenceDiagram
    participant B as Browser
    participant A as TeacherGradeBookReports
    B->>A: sign-in form (username + password)
    A->>A: verify hash, check rate limit
    A-->>B: session cookie
```

### Password + TOTP
```mermaid
sequenceDiagram
    participant B as Browser
    participant A as TeacherGradeBookReports
    B->>A: username + password
    A-->>B: ask for the 6-digit code
    B->>A: code (or recovery code)
    A->>A: verify against the stored secret
    A-->>B: session cookie
```

### OpenID Connect (the app's own client)
```mermaid
sequenceDiagram
    participant B as Browser
    participant A as TeacherGradeBookReports
    participant P as Provider (Google, Entra, ...)
    B->>A: GET /login/oidc
    A-->>B: redirect to provider (state, nonce, PKCE)
    B->>P: sign in
    P-->>B: redirect back with a code
    B->>A: GET /login/oidc/callback
    A->>P: exchange code (+ PKCE verifier)
    P-->>A: ID token
    A->>A: verify signature, issuer, audience = this app's client id, nonce
    A->>A: apply allow-list / role mapping
    A-->>B: session cookie
```

### Edge SSO (signed in at the front door)
```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Caddy
    participant O as oauth2-proxy
    participant A as TeacherGradeBookReports
    B->>C: GET /login/edge
    C->>O: forward_auth /oauth2/auth
    alt not signed in
        O-->>C: 401
        C-->>B: redirect to oauth sign-in (Google), then back
    else signed in
        O-->>C: 202 + Authorization: Bearer <Google ID token>
        C->>A: GET /login/edge + Authorization
    end
    A->>A: peer must be a trusted proxy (TCP address, never a header)
    A->>A: verify signature, issuer, expiry, audience = proxy's client id
    A->>A: apply the same allow-list / role mapping
    A-->>B: session cookie, redirect to the app
```
If the app refuses (not on the list, bad token, untrusted peer) the person lands on the normal sign-in page with a message, and every other method still works.

## Edge SSO

Edge SSO is the name for "the reverse proxy already signed this person in, so do not ask again". It differs from a trusted-header scheme in one way that matters: the app does not believe a header. It receives the provider's **signed ID token** and checks it itself, so a forged request cannot pass as a signed-in person.

What the app checks, in order:

1. The route exists only when the audience is configured (otherwise 404).
2. The TCP peer is a trusted proxy (never `X-Forwarded-For`).
3. The token is signed by the provider's published keys with an asymmetric algorithm (RS256); `alg: none` and HMAC are refused.
4. Issuer, expiry and **audience = the proxy's client id** (not this app's own client id, so a token minted for the app's own login does not work here).
5. The email is verified by the provider and on this app's own allow-list; the role comes from the app's own mapping, never from the proxy.
6. Failures count against the sign-in rate limit and are logged; the person is sent to the normal sign-in page.

It never counts as a fresh or step-up sign-in, and it never replaces the app's other methods.

## Configuration

| Setting | Where |
|---|---|
| OIDC | `AUTH=oidc`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_ALLOWED_DOMAINS`, `OIDC_ADMIN_EMAILS`, `OIDC_DISPLAY_NAME` |
| Edge SSO audience | `OIDC_EDGE_AUDIENCE` |
| Skip the sign-in page | `OIDC_AUTO_EDGE=true`: `/login` from a trusted proxy goes straight to `/login/edge`. Not while a message is waiting (a refusal) and not after sign-out (`/login?manual=1`). |
| Trusted proxies | `OIDC_EDGE_TRUSTED_PROXIES` (addresses or CIDRs; the app refuses to start with an audience and no proxies) |
| Who may sign in | Same domain allow-list (`OIDC_ALLOWED_DOMAINS`) and admin list as the browser flow. |

The audience is the Google client id used by `oauth2-proxy` (the `oauth` stack). The Caddy side is the `edge_sso` snippet; see `~/docker/docs/edge-sso.md` for the shared spec, including the Caddy route for this app (host: gradebookreport.macleodtech.ca, path `/login/edge`).

## Tests

`src/tests.rs` (`edge_single_sign_on`).
