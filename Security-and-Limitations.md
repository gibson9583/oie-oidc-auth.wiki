# Security and limitations

## What is protected, and how

| Threat | Defence |
|---|---|
| Stolen or forged ID token presented to the engine | Only a one-time ticket issued by the engine's own callback is a credential. A token handed to the login directly is refused without being examined. |
| Authorization code injected into another user's session | `state` is bound to the sealed transaction cookie; PKCE binds the code to the verifier the engine created; the nonce binds the token to the attempt. |
| Client secret exposure | Encrypted with the engine's key before it is stored, so the raw plugin-properties view and configuration exports show ciphertext; a value that is not sealed or does not decrypt is refused. Shown masked in the tab, never returned by the extension's API, and excluded from the audit event. Sent with HTTP Basic unless discovery advertises `client_secret_post` but not `client_secret_basic`. |
| Token replay | Ticket single-use; the token behind it is remembered for `max-token-age-seconds` plus the clock skew, the whole window in which it would still validate. |
| Algorithm confusion | Asymmetric algorithms only; `none` and HMAC refused regardless of configuration. |
| Local-account takeover by a provider username collision | Existing accounts are refused unless listed in `linked-accounts`; every SSO account is bound to `issuer#subject`. |
| Deprovisioned user keeping an engine password | SSO-managed accounts refuse local passwords while SSO is active. Accounts deliberately kept in `linked-accounts` are the exception and retain both sign-in methods. |
| Open redirect through the return path | Validated as a path on the web administrator, normalised, capped at 2 KB; anything else collapses to `/`. |
| Driving the engine into outbound token exchanges | The callback—the step that always exchanges a code—is throttled per client address and in total. `/start` is not throttled and can refresh the cached discovery document when its TTL expires. |
| Slow or oversized provider responses | Discovery and JWKS requests have 10-second request timeouts; token exchange has 15 seconds. All three response bodies are capped at 1 MiB and cancelled mid-read when the cap is exceeded. |
| Crafted `/oidc/callback?error=` links | The web administrator ignores a callback this tab did not start unless it carries a code. |
| OIDC settings API misuse | Its configuration operations require `manageOIDC`; save and test operations are audited without their bodies; operator pins cannot be overwritten from the tab. |

## Trust boundaries

- **The identity provider is trusted** to authenticate users and to publish honest claims. Whoever administers it can grant any role that the policy maps.
- **Holders of `manageOIDC`** can repoint the engine at any provider. Grant it as carefully as user management.
- **`roles.infer`** trusts the claim's contents to name roles. Use it only with a curated claim.
- **Provisioning without RBAC** makes every provisioned user a full administrator. The engine warns at startup; it does not refuse.

## Limitations in 1.0

- **No RP-initiated or front-channel logout.** Signing out ends the engine session only.
- **Confidential clients only.** A client secret is required; public clients are not supported.
- **One identity provider per engine.** The engine loads exactly one authorization plugin.
- **One role per user**, because the RBAC extension holds one.
- **Replay protection is per engine process.** The memory of spent tokens is lost on restart and not shared between nodes; within `max-token-age-seconds` a captured token could be presented once per node. The nonce and single-use ticket are the primary defences.
- **Deprovisioning takes effect at the next sign-in.** Open sessions are not ended, and engine accounts are not removed.
- **A local password that begins `oidc:`** is routed to the SSO path and fails there. Self-inflicted and easily avoided.
- **An export restored onto a different engine** carries the client secret encrypted under the exporting engine's key. Unless the keystore came along, the secret must be entered again in the tab; everything else restores as is.

## Reporting a security issue

Open a private security advisory on the [repository](https://github.com/gibson9583/oie-oidc-auth/security/advisories) rather than a public issue.
