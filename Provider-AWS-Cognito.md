# Provider guide: AWS Cognito

Cognito user pools speak OpenID Connect through their hosted UI domain. User pool **groups** appear in the ID token as `cognito:groups`, and the pool username as `cognito:username`.

## 1. The user pool needs a domain

**Amazon Cognito → User pools → (pool) → App integration → Domain.** Without a domain there is no authorization or token endpoint. A Cognito-prefixed domain (`https://<prefix>.auth.<region>.amazoncognito.com`) is enough; discovery points the engine at it.

## 2. Create the app client

**App integration → App clients → Create app client.**

| Setting | Value |
|---|---|
| Application type | **Confidential client** (traditional web application) |
| Name | `oie-web-administrator` |
| Client secret | **Generate a client secret** |
| Allowed callback URLs | `https://<web-administrator-url>/oidc/callback` |
| Identity providers | *Cognito user pool* (and any federated provider you use) |
| OAuth 2.0 grant types | **Authorization code grant** |
| OpenID Connect scopes | **openid**, **profile**, **email** |

After creation, the client page shows the **Client ID** and the **Client secret** (behind a *Show* control).

## 3. Groups

**Users → Groups → Create group** for each engine role, for example `oie-admins`, `oie-operators`. Add users to the groups. Group names appear in the ID token as `cognito:groups`; no mapper configuration is needed.

## 4. The engine policy

| Field | Value |
|---|---|
| Discovery URL | `https://cognito-idp.<region>.amazonaws.com/<user-pool-id>/.well-known/openid-configuration` |
| Client ID | the app client ID |
| Client secret | the app client secret |
| Web administrator URL | `https://<web-administrator-url>` |
| Sign-in button label | `AWS` |
| Username claim | `cognito:username` (or `email`, if the pool uses email as the sign-in identifier) |
| Email claim | `email` |
| Name claim | `name` |
| JIT provision unknown users | on, once the RBAC extension is installed |
| Roles claim | `cognito:groups` |
| Claim-to-role mappings | `oie-admins=Administrator`, `oie-operators=Operator` |
| Default role | `Viewer` |

From the environment:

```sh
OIE_OIDC_ENABLED=true
OIE_OIDC_DISCOVERY_URL=https://cognito-idp.us-east-1.amazonaws.com/us-east-1_AbCdEfGhI/.well-known/openid-configuration
OIE_OIDC_CLIENT_ID=<app-client-id>
OIE_OIDC_CLIENT_SECRET=<app-client-secret>
OIE_OIDC_WEB_ADMINISTRATOR_URL=https://oie.example.com
OIE_OIDC_PROVIDER_LABEL=AWS
OIE_OIDC_USERNAME_CLAIM=cognito:username
OIE_OIDC_JIT_ENABLED=true
OIE_OIDC_ROLES_CLAIM=cognito:groups
OIE_OIDC_ROLES_MAP=oie-admins=Administrator,oie-operators=Operator
OIE_OIDC_ROLES_DEFAULT=Viewer
```

The user pool ID is the `<region>_<id>` value on the pool's overview page. The discovery document's issuer is `https://cognito-idp.<region>.amazonaws.com/<user-pool-id>`, while the authorize and token endpoints are on the hosted UI domain; the engine follows the document.

## 5. Verify

1. **Test connection** reports the issuer above and two signing keys, which is what a pool publishes.
2. Sign in as a member of `oie-admins`. The engine account is created with the pool username; RBAC shows *Administrator*.
3. Sign in as a user in no group: the default role.

## Notes

- Cognito's token endpoint supports `client_secret_basic` and `client_secret_post`. Its discovery metadata advertises Basic, which the engine prefers, so no extra setting is needed.
- `name` is present only if the pool has the *name* standard attribute and the user has a value for it. Leave the name claim as is; a missing claim leaves the profile fields empty rather than failing the sign-in.
- Group names are what the pool shows; precedence values in Cognito groups do not affect the mapping. The first mapping hit in the order the token lists the groups wins, so keep one engine-relevant group per user where possible.
- Federated users (SAML or social providers through the pool) get usernames of the form `<provider>_<id>`; use `email` as the username claim for them.
