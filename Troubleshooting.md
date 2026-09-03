# Troubleshooting

Start with the **Settings → OIDC Authentication** tab and its banner, then the login card. The engine writes `WARN` when the emergency switch is set, a policy is rejected, or JIT provisioning is enabled without RBAC. Healthy active and disabled state lines are visible only at `DEBUG`; [[Installation]] lists all four variants.

For the full story behind any decision, raise the extension's logger to `DEBUG` in the engine's `conf/log4j2.properties`:

```properties
logger.oidc.name = org.openintegrationengine.plugins.oidc
logger.oidc.level = DEBUG
```

At `DEBUG`, accepted logins, account renames, actual role changes, and default-role reasoning become visible. Default-role lines include the claim name and values received. Exceptions during callback or login and operational failures remain at `WARN`; expected failures can return a message without a log line, and a mapped role that is already correct produces no role-change line.

## No SSO button on the login card

| Cause | Check |
|---|---|
| The policy is disabled or rejected | The tab and `/public`; rejected policies also log a warning. Enable `DEBUG` to see a deliberately disabled policy in the log. |
| The emergency switch is set | `OIE_OIDC_DISABLED` in the engine's environment; the tab says so. |
| The web administrator is talking to a different engine | With several engines, the picker's selection decides which engine is asked. |
| The extension did not load | `/api/extensions/oidcauth/public` returns 404 and the settings tab is absent even for an administrator. Check `extensions/oidcauth/plugin.xml` exists. |
| The card remembers a local-sign-in preference | *Use local sign-in* was chosen earlier in this browser. The *Sign in with SSO* link switches back. |

You can ask the engine directly. The header is mandatory on every engine API call:

```sh
curl -sk -H 'X-Requested-With: OpenIntegrationEngine' -H 'Accept: application/json' \
  https://engine:8443/api/extensions/oidcauth/public
# {"string":"{\"configured\":true,\"providerLabel\":\"Example SSO\",\"autoRedirect\":false}"}
```

## Extensions → OIDC Authentication → Properties shows the policy

That action dumps any plugin's stored properties raw; it is read-only and it is the same data the settings tab edits. The client secret appears there as ciphertext beginning `enc:`, because it is encrypted with the engine's key before it is stored. Manage the policy in the settings tab.

## The tab says the secret is stored unencrypted, or could not be decrypted

The stored value was written in the clear (including by 1.0.0 or a raw write to the plugin properties) or was encrypted under another engine's key (a configuration export restored elsewhere). For a plaintext 1.0.0 value, open the tab and save; 1.0.1 seals the existing value before writing it. For ciphertext from another engine, enter the secret again because saving the mask retains the unreadable ciphertext. `OIE_OIDC_CLIENT_SECRET` can supply an operator-pinned value while it remains set.

## The tab is missing

The web module probes `GET /api/extensions/oidcauth/configuration`; a `403` hides the tab. Holders of the RBAC admin role always pass; other roles need `manageOIDC` granted explicitly. Without RBAC every signed-in user passes. Other failures leave the tab visible so it can show the connection error.

## Messages on the login card

| Message | Meaning |
|---|---|
| *SSO is unavailable. Use local sign-in.* | The engine could not start the flow after accepting the policy: discovery was unreachable or invalid, or the discovery document names no `authorization_endpoint`. Log line `OIDC sign-in could not start`. |
| *The identity provider declined sign-in.* | The provider sent back an `error` instead of a code: the user cancelled, is not assigned to the application, or the provider refused the request. Look at the provider's log for the reason. |
| *SSO sign-in could not be completed. Try again, or use local sign-in.* | The engine refused the callback: state mismatch, an expired or missing transaction cookie (more than ten minutes passed, or cookies are blocked), the code exchange failed, or the token failed validation. Log line `OIDC sign-in could not complete` names which. |
| *SSO sign-in expired or was already used. Try again.* | The ticket was older than sixty seconds, or was redeemed twice. |
| *SSO sign-in was rejected.* | The engine refused the credential at login: it was not a ticket, the account is not linked, provisioning is off, the subject binding does not match, or a username collision occurred. Account and binding failures write `OIDC login rejected` with the reason; a non-ticket is refused without being examined or logged. |
| *SSO assertion was already used.* | The same token was presented twice. |
| *SSO is disabled on this engine.* | The policy is off or rejected, the extension is not initialized, or the emergency switch is set. |
| *This account signs in through SSO.* | A local password was used for an account bound to the provider. Sign in through SSO, link the account, or switch SSO off for break-glass ([[Users-and-Roles]]). |
| *Account locked out. Try again later.* | The engine's own lockout for the local password path. |

## The token exchange fails

The engine log says `token exchange failed: <reason>`, where the reason is the provider's `error` code.

| Reason | Usual cause |
|---|---|
| `invalid_grant` | The redirect URI registered at the provider differs from `<web-administrator-url>/oidc/callback`, character for character, or the code was already used or expired. |
| `invalid_client` | Wrong client ID or secret, or the client is public rather than confidential. |
| `unauthorized_client` | The client is not allowed the authorization code grant. |
| `invalid_request` | Usually a missing PKCE setting or an unregistered scope. |

## Roles are being ignored

Everyone gets `roles.default` even though a mapping exists. Almost always the claim is in the access token, not the ID token. See [[Users-and-Roles]] and the provider guide's roles section. At `DEBUG`, the log shows `claim 'groups' carried []` when nothing arrived.

If the claim arrives but no role changes, check that the mapping's target names an RBAC role exactly (the log warns `OIDC role '<name>' does not exist`), and that `roles.sync` is not `never`.

## Test connection fails

| Error | Meaning |
|---|---|
| `discovery-url is required` | The field is empty. |
| `… must be https (or http on localhost)` | Plain HTTP to a remote provider is refused. |
| `OIDC discovery failed` | The URL answered something other than 200. Fetch it with `curl` from the engine host; firewalls and proxies are the usual cause. |
| `Incomplete OIDC discovery document` | The document lacks `issuer` or `jwks_uri`. The URL is probably not a discovery document. |
| `JWKS at … contains no keys` / `has no signing keys matching allowed-algorithms` | The provider publishes no key the policy can verify with. Compare the provider's signing algorithm with `allowed-algorithms`. |
| `… exceeded 1048576 bytes` | The URL returned something far larger than an identity document. |

## After an upgrade, SSO stopped

When moving from 1.0.0 to 1.0.1, the warning says `OIDC authentication is not configured: client-secret is stored unencrypted`. Open the tab and save to seal the existing plaintext value, or enter a new secret first. If an export came from an engine with a different keystore, the warning says the secret `could not be decrypted with this engine's key`; enter it again before saving.

## Sign-in loops or lands on a blank card

- The browser blocks the transaction cookie. It is `SameSite=Lax` and `Secure` when the web administrator is served over HTTPS; a web administrator URL configured as `https://…` but opened over `http://` never receives it.
- The clock on the engine host is off. `iat` in the future beyond `clock-skew-seconds` is refused. Check NTP.

## Everyone is throttled

The callback allows sixty attempts a minute per client address and six hundred in total. The client address is the first `X-Forwarded-For` value whenever that header is present, otherwise the peer address; the total bucket remains authoritative even if a direct caller forges the header. The web administrator's proxy normally supplies the client address. If another proxy in front of it does not preserve the header, all users can share one per-client bucket.

## Reading the audit log

A save appears as **Manage OIDC configuration** and a test as **Test OIDC configuration**, each with the user and outcome and no body. Sign-ins appear as ordinary login events under the mapped username.
