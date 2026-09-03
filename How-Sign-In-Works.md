# How sign-in works

The extension runs the Authorization Code flow with PKCE as a confidential client, entirely inside the engine. The web administrator relays three short messages and never handles a token.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (login card)
    participant E as Engine (OIDC extension)
    participant P as Identity provider

    B->>E: GET /api/extensions/oidcauth/public
    E-->>B: configured, providerLabel, autoRedirect
    B->>E: POST /api/extensions/oidcauth/start {return}
    Note over E: fresh state, nonce, PKCE verifier<br/>sealed into an HttpOnly cookie
    E-->>B: authorize URL
    B->>P: GET authorize (client_id, redirect_uri, state, nonce, code_challenge)
    P-->>B: 302 to <web-administrator-url>/oidc/callback?code&state
    B->>E: POST /api/extensions/oidcauth/callback {code, state}
    Note over E: open the seal, check state
    E->>P: POST token (code, redirect_uri, code_verifier) + client authentication
    P-->>E: id_token
    Note over E: validate signature, iss, aud, exp, nbf, iat, nonce
    E-->>B: one-time ticket, return path
    B->>E: POST /users/_login username=oidc password=oidc:ticket:<id>
    Note over E: redeem ticket, map claims, provision, sync role
    E-->>B: session cookie (or an MFA challenge)
```

## Step by step

1. **The card asks the engine whether it offers SSO.** `/public` is the only pre-authentication endpoint that reveals anything, and it reveals only whether SSO is on, the button label, and whether to redirect at once.
2. **Start.** The card posts where the user was heading. The engine creates a state, a nonce, and a PKCE verifier, seals them with AES-GCM into a cookie only the engine can read (`oie-oidc-txn`, HttpOnly, SameSite=Lax, ten minutes), and returns the provider's authorize URL.
3. **The provider authenticates the user** however it is configured to: password, MFA, passkeys, a corporate session that is already open.
4. **The provider sends the browser back** to `<web-administrator-url>/oidc/callback`, a route of the web administrator, with the code and the state. The engine cannot be the redirect target itself: it requires an `X-Requested-With` header on every API request, which a redirect cannot carry.
5. **Callback.** The card posts the code and state to the engine. The engine opens the sealed cookie, checks the state, and clears the cookie so the attempt cannot be retried with a different code.
6. **Code exchange.** The engine calls the provider's token endpoint with the code, the redirect URI, and the PKCE verifier, authenticating with the client secret over HTTP Basic (or in the body, if the provider's discovery document says that is all it accepts). The secret never reaches the browser; it is sent only in this engine-to-provider request.
7. **Validation.** Signature against the provider's published keys, algorithm allow-list, issuer, audience (and `azp` on multi-audience tokens), `exp`, `nbf`, `iat` with the configured skew, maximum age, and the nonce from the sealed cookie.
8. **A ticket, not a token.** The validated token is parked under a random 256-bit id for sixty seconds, redeemable once. The browser receives the id.
9. **The ordinary login.** The card signs in with username `oidc` and password `oidc:ticket:<id>`. The engine's login servlet hands that to the extension, which redeems the ticket, validates the token once more, checks it has not been spent, resolves the user ([[Users-and-Roles]]), syncs the role, and answers with the real username. The session, the login audit event, and any second factor demanded by an MFA extension are exactly what a password sign-in produces.

Only a ticket is accepted at step 9. An ID token presented to the login directly, however it was obtained, is refused without being examined.

## Why the callback is a route of the web administrator

The engine rejects any API request that lacks `X-Requested-With`, so a provider redirect can never land on an engine endpoint. The web administrator owns the `/oidc/callback` route instead; its login card reads the query string, scrubs it from the address bar, and relays the values to the engine. Nothing about the sign-in runs in the web administrator's server, which is why the same setup works in every deployment of it.

## What the user sees

- **Before:** the login card with *Sign in with `<label>`* and *Use local sign-in* underneath. With `auto-redirect` on, the card goes to the provider immediately.
- **During:** the provider's own pages.
- **After:** the page they were on before signing in, or the dashboard. If the engine refused the sign-in, the card says why and offers a retry that asks the provider to re-authenticate rather than silently replay its session.
- **Signed in through SSO:** *Change Password* is not offered for that session. JIT-created accounts have no engine password; explicitly linked accounts may still have one and can use it from local sign-in.

## Sign-out

Signing out ends the engine session. The provider's session is untouched: there is no RP-initiated logout in this release, so the next SSO sign-in may succeed without a password prompt. With `auto-redirect` on, the card is shown once after a sign-out instead of bouncing straight back. To end the provider session, sign out at the provider.

## Timings and limits

| What | Value |
|---|---|
| Sealed transaction cookie | 10 minutes |
| Ticket | 60 seconds, single use |
| Discovery and signing-key cache | `jwks-cache-ttl-seconds`, default 300 |
| Unknown signing key refetch | at most every 30 seconds |
| Callback throttle | 60 per minute per client address, 600 per minute in total |
| Capacity guards | 10,000 pending tickets; the replay cache refuses further tokens once it is over 10,000. Neither evicts live entries. |

## What gets audited

- Every sign-in produces the engine's normal login event, under the mapped username.
- Saving the policy is recorded as **Manage OIDC configuration** with the user and the outcome. The policy body is deliberately excluded, so the client secret never enters the audit log.
- **Test OIDC configuration** is recorded the same way, since it makes the engine fetch a URL of the caller's choosing.
- Accepted logins, account renames, actual role changes, and default-role reasoning are logged at `DEBUG` under `org.openintegrationengine.plugins.oidc`. Exceptions during callback or login and operational problems (an unknown role, RBAC unavailable, or a refused demotion of the last administrator) are `WARN`. Expected failures such as an invalid or spent ticket return a message without necessarily writing a log line.
