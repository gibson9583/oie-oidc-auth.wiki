# Provider guide: Okta

Okta issues ID tokens from either its **org authorization server** or a **custom authorization server** (the built-in one is called `default`). Both work. The org server is simpler and is used below; the custom-server differences are listed at the end.

## 1. Create the application

**Admin console → Applications → Applications → Create App Integration.**

| Setting | Value |
|---|---|
| Sign-in method | **OIDC - OpenID Connect** |
| Application type | **Web Application** |
| App integration name | `OIE web administrator` |
| Grant type | **Authorization Code** (leave the others off) |
| Sign-in redirect URIs | `https://<web-administrator-url>/oidc/callback` |
| Sign-out redirect URIs | leave empty; the engine does not use RP-initiated logout |
| Controlled access | the groups that should be able to sign in |

Save. On the **General** tab, *Client Credentials* shows the **Client ID** and, with *Client authentication* set to **Client secret**, the **Client secret**. Copy both.

## 2. Put groups in the ID token

Open the application's **Sign On** tab → **OpenID Connect ID Token** → Edit:

| Setting | Value |
|---|---|
| Issuer | *Okta URL* (the org authorization server) |
| Groups claim type | **Filter** |
| Groups claim filter | `groups` **Matches regex** `.*` |

Save. Every group the user belongs to is now listed in the ID token under `groups`. Narrow the regex (for example `^oie-`) if users belong to many groups.

The org authorization server returns this claim only when the authorization request includes the `groups` scope. The extension's default scopes do not include it, so add it to the engine policy below.

## 3. The engine policy

| Field | Value |
|---|---|
| Discovery URL | `https://<your-org>.okta.com/.well-known/openid-configuration` |
| Client ID | from the application's General tab |
| Client secret | from the same place |
| Web administrator URL | `https://<web-administrator-url>` |
| Sign-in button label | `Okta` |
| Scopes | `openid profile email groups` |
| Username claim | `preferred_username` (the Okta username, usually the email address) |
| Email claim | `email` |
| Name claim | `name` |
| JIT provision unknown users | on, once the RBAC extension is installed |
| Roles claim | `groups` |
| Claim-to-role mappings | `oie-admins=Administrator`, `oie-operators=Operator` |
| Default role | `Viewer` |

From the environment:

```sh
OIE_OIDC_ENABLED=true
OIE_OIDC_DISCOVERY_URL=https://acme.okta.com/.well-known/openid-configuration
OIE_OIDC_CLIENT_ID=0oa…
OIE_OIDC_CLIENT_SECRET=<client-secret>
OIE_OIDC_WEB_ADMINISTRATOR_URL=https://oie.acme.com
OIE_OIDC_PROVIDER_LABEL=Okta
OIE_OIDC_SCOPES="openid profile email groups"
OIE_OIDC_JIT_ENABLED=true
OIE_OIDC_ROLES_CLAIM=groups
OIE_OIDC_ROLES_MAP=oie-admins=Administrator,oie-operators=Operator
OIE_OIDC_ROLES_DEFAULT=Viewer
```

## 4. Verify

1. **Test connection** reports the issuer `https://<your-org>.okta.com` and the signing keys.
2. Sign in as a member of `oie-admins`. The account appears under **Settings → Users** and RBAC shows *Administrator*.
3. Remove the user from the group at Okta and sign in again: the role drops to the default at that sign-in.

## Using a custom authorization server instead

Custom servers let you scope the groups claim per application and use the `default` server's own signing keys.

- Discovery URL: `https://<your-org>.okta.com/oauth2/default/.well-known/openid-configuration` (issuer `https://<your-org>.okta.com/oauth2/default`).
- Groups claim: **Security → API → Authorization Servers → default → Claims → Add Claim** with name `groups`, *Include in token type* **ID Token / Always**, value type **Groups**, filter *Matches regex* `.*`, *Include in* any scope.
- The application's *Sign On* tab groups-claim setting applies to the org server only.

## Notes

- Okta rejects a token request that presents client credentials both in the header and in the body. The engine sends them once, in the `Authorization` header, which Okta accepts.
- Okta's `sub` is the user's Okta ID and is stable across applications, so a linked account's `issuer#subject` is `https://<your-org>.okta.com#00u…`.
- Users who are not assigned to the application are refused by Okta before any code is issued; the login card reports *The identity provider declined sign-in.*
