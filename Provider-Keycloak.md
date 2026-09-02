# Provider guide: Keycloak

Keycloak is the reference setup for this extension, and the one the screenshots come from. The plan: one confidential client, group membership written into the **ID token** under `groups`, and the engine mapping those groups to RBAC roles.

Screens are from Keycloak 26; earlier versions arrange the same settings slightly differently.

## 1. Create the client

**Clients → Create client.**

| Step | Setting | Value |
|---|---|---|
| General settings | Client type | **OpenID Connect** |
| | Client ID | `oie-web-administrator` |
| Capability config | Client authentication | **On** (this makes it confidential) |
| | Authorization | Off |
| | Authentication flow | **Standard flow** on; everything else off |
| Login settings | Valid redirect URIs | `https://<web-administrator-url>/oidc/callback` |
| | Web origins | leave empty; the browser never calls Keycloak's API directly |

Save. Under **Credentials**, *Client Authenticator* is *Client Id and Secret*; copy the **Client secret**.

![The client's access settings with the redirect URI](images/keycloak-client-access-settings.png)

![Capability config: client authentication on, standard flow only](images/keycloak-client-capability.png)

![The client secret under Credentials](images/keycloak-client-credentials.png)

## 2. Put groups in the ID token

Keycloak's default `roles` scope writes realm and client roles into the **access token only**. The engine validates the ID token, so without a mapper every user lands on the default role. Group membership is the cleanest signal:

1. **Groups → Create group** for each engine role, for example `Administrator`, `Operator`, `Viewer`, and add users to them.

   ![Groups named after the engine roles](images/keycloak-groups.png)

2. Open the client → **Client scopes** tab → **`oie-web-administrator-dedicated`** → **Add mapper → By configuration → Group Membership**.

| Setting | Value |
|---|---|
| Name | `oie groups` |
| Token Claim Name | `groups` |
| Full group path | **Off** (otherwise values arrive as `/Administrator`) |
| Add to ID token | **On** |
| Add to access token | either |
| Add to userinfo | either |

![The dedicated client scope with the group mapper](images/keycloak-dedicated-scope-mappers.png)

![Group Membership mapper: claim groups, full path off, add to ID token on](images/keycloak-group-mapper.png)

### Using Keycloak roles instead

If you would rather map **client roles**, add a *User Client Role* mapper to the dedicated scope: Client ID `oie-web-administrator`, Token Claim Name `roles`, *Multivalued* on, *Add to ID token* on; then set the engine's roles claim to `roles`. For **realm roles**, either add a *User Realm Role* mapper the same way, or open **Client scopes → roles → Mappers → realm roles** and switch *Add to ID token* on, then use the roles claim `realm_access.roles`.

## 3. The engine policy

| Field | Value |
|---|---|
| Discovery URL | `https://<keycloak>/realms/<realm>/.well-known/openid-configuration` |
| Client ID | `oie-web-administrator` |
| Client secret | from the Credentials tab |
| Web administrator URL | `https://<web-administrator-url>` |
| Sign-in button label | `Keycloak`, or your organisation's name |
| Username claim | `preferred_username` |
| Email claim | `email` |
| Name claim | `name` |
| JIT provision unknown users | on, once the RBAC extension is installed |
| Roles claim | `groups` |
| Claim-to-role mappings | `Administrator=Administrator`, `Operator=Operator` — or turn on **Infer roles by name** when the group names equal the RBAC role names |
| Default role | `Viewer` |

![The policy in the settings tab](images/settings-oidc-tab.png)

From the environment:

```sh
OIE_OIDC_ENABLED=true
OIE_OIDC_DISCOVERY_URL=https://sso.example.org/realms/oie/.well-known/openid-configuration
OIE_OIDC_CLIENT_ID=oie-web-administrator
OIE_OIDC_CLIENT_SECRET=<client-secret>
OIE_OIDC_WEB_ADMINISTRATOR_URL=https://oie.example.org
OIE_OIDC_PROVIDER_LABEL=Keycloak
OIE_OIDC_JIT_ENABLED=true
OIE_OIDC_ROLES_CLAIM=groups
OIE_OIDC_ROLES_INFER=true
OIE_OIDC_ROLES_DEFAULT=Viewer
```

A local Keycloak for development is fine over plain HTTP: the engine accepts `http://localhost:<port>/...` for both the discovery URL and the web administrator URL.

## 4. Verify

1. **Test connection** reports the issuer `https://<keycloak>/realms/<realm>` and the realm's signing keys.
2. Sign in as a member of the `Administrator` group. **Settings → Users** shows the account; RBAC shows *Administrator*.
3. Move the user to another group in Keycloak and sign in again: the role follows at that sign-in, without an engine restart.

To see the claims Keycloak actually sends, open the client's **Client scopes** tab → **Evaluate**, pick a user, and look at *Generated ID token*.

## Notes

- The token's `sub` is the Keycloak user's UUID, so a linked account's binding is `https://<keycloak>/realms/<realm>#<uuid>`. The tab prefills the issuer half once a sign-in has fetched discovery.
- Keycloak advertises both `client_secret_basic` and `client_secret_post`; the engine uses Basic.
- *Front channel logout* and *Backchannel logout* settings on the client are unused; the engine performs no RP-initiated logout.
