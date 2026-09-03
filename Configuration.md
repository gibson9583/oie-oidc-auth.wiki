# Configuration

Everything is configured in the web administrator under **Settings → OIDC Authentication**. The policy is stored in the engine's database as the extension's plugin properties, so it survives restarts, rides database backups, and is carried by server-configuration exports and restores. There is no configuration file.

The **client secret is encrypted with the engine's key** before it is stored. **Extensions → OIDC Authentication → Properties**, which dumps any plugin's stored properties raw, and a configuration export therefore show ciphertext for it. A secret stored in the clear, or one that another engine's key cannot decrypt, is refused at startup. Saving a 1.0.0 plaintext value through this tab seals it; ciphertext restored without its original engine key must be replaced.

![Settings → OIDC Authentication](images/settings-oidc-tab.png)

## The tab

- **Enable OIDC login** unlocks the rest of the form. Fill in the provider, save, and the login card starts offering SSO. No restart.
- **Save** validates the whole policy first. A policy the engine would reject is never written: the error names the key.
- **Refresh** re-reads what the engine holds, discarding unsaved edits.
- **Test connection** fetches the discovery document and the signing keys for the values currently on the form and reports the issuer and how many keys could verify a token. It changes nothing and saves nothing.
- The **redirect URI** to register at the provider is shown above the form as soon as the web administrator URL is entered. It is always `<web-administrator-url>/oidc/callback`.
- A banner at the top reports two states the stored values cannot express: the engine **rejected** the policy at load (with the reason), or the **emergency switch** is set. Either way SSO is off, whatever the form shows.
- Keys an operator has **pinned** with an environment variable or system property are shown read-only and are left out of saves, so a pinned value can never be written into the stored policy by accident.

The **client secret** is never returned by the engine. The field shows a mask once a secret is stored; saving the form with the mask untouched keeps the stored value. Type a new secret to replace it.

The **default role** and every **claim-to-role mapping** target are picked from the roles RBAC knows. **Linked accounts** pick the engine user from a list and, once a sign-in has fetched discovery, prefill the `issuer#` half from the issuer the engine actually saw. The claim fields suggest the usual names as you type and stay free text.

![Test connection reports the issuer and the usable signing keys](images/settings-test-connection.png)

## Policy keys

### Provider

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Master switch. Nothing below is required while this is off. |
| `discovery-url` | | The provider's `.../.well-known/openid-configuration`. HTTPS, or plain HTTP for `localhost` only. |
| `client-id` | | The client registered at the provider. |
| `client-secret` | | Its secret. Stored in the engine, shown masked, never returned. |
| `web-administrator-url` | | The address browsers open the web administrator at, for example `https://oie.example.org` or `https://host:8443/oie-webadmin`. HTTPS, or `localhost` over HTTP. No query, fragment, or credentials; a trailing slash is dropped. The redirect URI is this plus `/oidc/callback`. |
| `scopes` | `openid profile email` | Space- or comma-separated scopes requested from the provider. `openid` is always included. |

### Sign-in card

| Key | Default | Meaning |
|---|---|---|
| `provider-label` | `SSO` | Text of the button: *Sign in with `<label>`*. |
| `auto-redirect` | `false` | Send visitors to the provider as soon as the card loads, instead of showing a button. *Use local sign-in* stays reachable, and the card is shown once after a sign-out. |

### Token validation

| Key | Default | Meaning |
|---|---|---|
| `username-claim` | `preferred_username` | The ID-token claim that becomes the engine username. Its value is NFKC-normalized and lower-cased before `username-prefix` is added; the result must use `a-z 0-9 . _ @ + : -` and be at most 128 characters. |
| `allowed-algorithms` | `RS256,RS384,RS512,ES256,ES384,ES512` | Signature algorithms accepted. Symmetric algorithms and `none` are refused whatever this says. |
| `clock-skew-seconds` | `60` | Tolerance applied to `exp`, `nbf`, and `iat`. |
| `max-token-age-seconds` | `300` | A token issued longer ago than this is refused even if not yet expired. Also bounds how long a spent token is remembered. |
| `jwks-cache-ttl-seconds` | `300` | How long the discovery document and signing keys are cached. A signing key the engine has not seen triggers one refetch, at most every 30 seconds. |

### Provisioning

| Key | Default | Meaning |
|---|---|---|
| `jit.enabled` | `false` | Create an engine user on first sign-in. Off by default; an absent key never means "provision". Install RBAC first. |
| `jit.email-claim` | `email` | Claim copied to the user's email, at creation and on every later sign-in. |
| `jit.name-claim` | `name` | Claim copied to first and last name. |
| `jit.organization-claim` | `organization` | Claim copied to the organization field. |
| `username-prefix` | | Prepended to the username claim, for example `sso-`, so provisioned accounts cannot collide with local ones. |
| `linked-accounts` | | `username=issuer#subject` pairs naming existing engine accounts that may sign in through SSO, and that keep their local password. |

### Roles (needs the RBAC extension)

| Key | Default | Meaning |
|---|---|---|
| `roles.claim` | `groups` | The claim carrying group or role names. A dotted path reaches into nested claims (`realm_access.roles`, `resource_access.<client-id>.roles`); a claim whose literal name contains dots is matched first. Lists contribute one value per item. A scalar is split on commas, or on whitespace when it contains no comma. **Must be in the ID token.** |
| `roles.map` | | `claim-value=RBAC role` pairs. First hit in claim order wins. |
| `roles.default` | | Role for a user no mapping matched. Required when OIDC is enabled and RBAC is installed, unless `roles.sync=never`. |
| `roles.sync` | `always` | `always` re-evaluates the role at every sign-in; `jit-only` sets it at provisioning only; `never` leaves roles to administrators. |
| `roles.infer` | `false` | With no mapping hit, a claim value that exactly names an existing RBAC role gets that role. Leave off unless the claim is curated: any matching value, `Administrator` included, grants the role. |

![The provisioning and role settings, further down the same form](images/settings-roles-section.png)

[[Users-and-Roles]] explains how these combine.

## Operator overrides and automation

Every key can be pinned with an environment variable or a system property. The pin wins over the stored policy while it is set, the tab shows the key read-only, and saves leave it untouched.

| Form | Rule | Example |
|---|---|---|
| Environment variable | `OIE_OIDC_` + key in upper case, `.` and `-` replaced by `_` | `OIE_OIDC_CLIENT_SECRET`, `OIE_OIDC_JIT_ENABLED`, `OIE_OIDC_ROLES_DEFAULT` |
| System property | `org.openintegrationengine.oidc.` + key | `-Dorg.openintegrationengine.oidc.discovery-url=…` |

An environment variable beats a system property for the same key. Pins are read at startup and at every save.

A container can therefore be provisioned entirely from its environment, with nothing typed into the tab:

```yaml
environment:
  OIE_OIDC_ENABLED: "true"
  OIE_OIDC_DISCOVERY_URL: https://sso.example.org/realms/oie/.well-known/openid-configuration
  OIE_OIDC_CLIENT_ID: oie-web-administrator
  OIE_OIDC_CLIENT_SECRET: ${OIE_OIDC_CLIENT_SECRET}
  OIE_OIDC_WEB_ADMINISTRATOR_URL: https://oie.example.org
  OIE_OIDC_PROVIDER_LABEL: Example SSO
  OIE_OIDC_JIT_ENABLED: "true"
  OIE_OIDC_ROLES_CLAIM: groups
  OIE_OIDC_ROLES_MAP: oie-admins=Administrator,oie-ops=Operator
  OIE_OIDC_ROLES_DEFAULT: Viewer
```

Booleans accept `true`/`false`, `yes`/`no`, `on`/`off`, and `1`/`0`. Anything else is refused rather than guessed, because a typo in `enabled` must not read as "off", and one in `jit.enabled` must not read as "on".

### Emergency switch

`OIE_OIDC_DISABLED=true` (or `-Dorg.openintegrationengine.oidc.disabled=true`) switches SSO off without touching the database or the UI. The login card stops offering it, every SSO attempt is refused, and local passwords work for every account. The tab shows the switch as set. Remove the variable and restart to resume.

## Several engines

The policy belongs to an engine. A web administrator that fronts several engines asks each one whether it offers SSO and runs the sign-in against the engine the visitor picked, so each engine can use a different provider, or none.

Next: pick a provider guide from the sidebar, then read [[Users-and-Roles]].
