# Provider guide: Microsoft Entra ID

Entra ID (formerly Azure AD) issues v2.0 ID tokens that carry the user's principal name and, when you configure them, app roles or group memberships. The plan below uses **app roles**, which produce readable role names in the token; groups are covered as an alternative.

Portal paths are as of 2026 and move occasionally; the setting names do not.

## 1. Register the application

**Microsoft Entra admin center → Identity → Applications → App registrations → New registration.**

| Setting | Value |
|---|---|
| Name | `OIE web administrator` (anything) |
| Supported account types | *Accounts in this organizational directory only* |
| Redirect URI | Platform **Web**, URI `https://<web-administrator-url>/oidc/callback` |

After registering, note the **Application (client) ID** and the **Directory (tenant) ID** from the Overview page.

## 2. Create a client secret

**Certificates & secrets → Client secrets → New client secret.** Copy the secret's **Value** immediately; it is shown once. (The *Secret ID* column is not the secret.)

Put a reminder in your calendar for the expiry date. When it lapses, sign-ins fail with `token exchange failed: invalid_client`.

## 3. Check the ID-token claims

**Token configuration → Add optional claim → ID:** add `email` if you want provisioned users to have an email address. The policy requests the `email` scope by default, but Entra does not guarantee an `email` claim for every account. The default `profile` scope requests `preferred_username` and `name` in v2.0 ID tokens; verify the claims your tenant actually issues.

## 4. Roles

### Option A: app roles (recommended)

1. **App roles → Create app role** for each engine role you want to hand out. Allowed member types *Users/Groups*; the **Value** is what appears in the token, for example `oie-admin`, `oie-operator`, `oie-viewer`.
2. **Enterprise applications → (your app) → Users and groups → Add user/group** and assign people or Entra groups to those roles. Only assigned users receive the role claim.
3. Optionally set **Properties → Assignment required? = Yes** on the enterprise application, so people who are not assigned cannot sign in at all.

App roles appear in the ID token as `roles`, a list of the values assigned. Nothing else is needed; Entra puts them in the ID token by default.

### Option B: security groups

**Token configuration → Add groups claim → Security groups**, and under *Customize token properties by type* tick **ID**. Entra emits group **object IDs** by default, so the most portable mappings use those IDs. Optional group-name formats depend on the group source and token configuration.

```
roles.claim = groups
roles.map   = 3f2a…-object-id=Administrator,9c1b…-object-id=Operator
```

Users in more than 200 groups get an overage claim instead of the list. This extension does not query Microsoft Graph to expand an overage claim, so role resolution falls through to inference or the default; app roles avoid the problem.

## 5. The engine policy

| Field | Value |
|---|---|
| Discovery URL | `https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration` |
| Client ID | the Application (client) ID |
| Client secret | the secret's Value |
| Web administrator URL | `https://<web-administrator-url>` |
| Sign-in button label | `Microsoft` |
| Username claim | `preferred_username` (the UPN, for example `jane@contoso.com`) |
| Email claim | `email` |
| Name claim | `name` |
| JIT provision unknown users | on, once the RBAC extension is installed |
| Roles claim | `roles` |
| Claim-to-role mappings | `oie-admin=Administrator`, `oie-operator=Operator` |
| Default role | `Viewer` |

The same policy from the environment:

```sh
OIE_OIDC_ENABLED=true
OIE_OIDC_DISCOVERY_URL=https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration
OIE_OIDC_CLIENT_ID=<application-client-id>
OIE_OIDC_CLIENT_SECRET=<secret-value>
OIE_OIDC_WEB_ADMINISTRATOR_URL=https://oie.contoso.com
OIE_OIDC_PROVIDER_LABEL=Microsoft
OIE_OIDC_JIT_ENABLED=true
OIE_OIDC_ROLES_CLAIM=roles
OIE_OIDC_ROLES_MAP=oie-admin=Administrator,oie-operator=Operator
OIE_OIDC_ROLES_DEFAULT=Viewer
```

Use the tenant ID rather than `common` or `organizations` in the discovery URL: the issuer must be a single tenant for the ID token's `iss` to validate.

## 6. Verify

1. **Test connection** should report the issuer `https://login.microsoftonline.com/<tenant-id>/v2.0` and several signing keys.
2. Sign in as a user assigned to an app role. Under **Settings → Users** the account exists with the UPN as its username, and RBAC shows the mapped role.
3. Sign in as an unassigned user. With *Assignment required* on, Entra refuses; otherwise the engine assigns the default role.

## Notes

- Entra's `sub` is pairwise per application. Linked accounts must use the `sub` the user gets **for this app**. Obtain an ID token issued to this application and inspect it with a trusted token viewer such as [jwt.ms](https://jwt.ms); the extension deliberately does not log the subject of an ordinary successful sign-in.
- Entra advertises `client_secret_basic` alongside `client_secret_post`; the engine uses Basic.
- Guest (B2B) users can have a `preferred_username` in the form `name_domain#EXT#@tenant.onmicrosoft.com`. The extension's username character set rejects `#`, so configure `email` or another claim that is present and uses the supported character set when guests will sign in.
