# Users and roles

How an ID token becomes an engine user, and how the provider's groups become engine roles.

## From token to user

1. **Username.** The value of `username-claim` (default `preferred_username`) is trimmed, NFKC-normalized, and lower-cased, then `username-prefix` is added. The result must be 1–128 characters from `a-z 0-9 . _ @ + : -`.
2. **Binding.** Every account that signs in through SSO is bound, permanently, to the token's `issuer#subject`. The binding is stored as the user preference `oidc.subject` on first sign-in and checked on every later one. A token whose subject does not match the account's binding is refused; the provider recycling a username for a different person cannot inherit the old account.
3. **Existing accounts are refused** unless the operator has listed them in `linked-accounts`. A local administrator account called `admin` does not become reachable through SSO just because the provider has a user named `admin`.
4. **Unknown accounts are created** only when `jit.enabled` is on. The token's email, name, and organization claims fill the profile.
5. **Profile refresh.** On every later sign-in, email, name, and organization are copied from the token when they differ. A claim the provider does not send never blanks the engine's copy.
6. **Renames.** If the provider renames someone, the account follows the new name because the subject binding is authoritative. A rename into a name that another account already holds is refused rather than merged.
7. **No setup wizard.** Provisioned accounts have first-login setup marked complete, so no client asks an SSO user to choose an engine password.

### Linking an existing account

To let an existing engine user sign in through SSO, add them under **Linked accounts** in the tab: pick the user, and enter the `issuer#subject` the provider will present. After any sign-in has fetched discovery, the tab prefills the `issuer#` half with the issuer exactly as the engine saw it; the subject is the `sub` claim of that person's token. Most providers show it in their user details or token debugger.

Linked accounts keep their local password. They are the one kind of account that can sign in both ways.

## Provisioning safely

`jit.enabled` is off by default and is never assumed on when the key is absent. Before turning it on:

- **Install the RBAC extension.** Without it the engine has no permission model, and every provisioned user is a full administrator on first sign-in. The engine logs a warning at startup when provisioning is on and RBAC is absent.
- **Set `roles.default`** to the least privileged role. With RBAC installed it is mandatory, and it bounds what a newly created user can do.
- **Restrict at the provider** which users may obtain a token for this client. Provisioning creates an account for anyone the provider will issue a token to.

## Roles

Roles need the RBAC extension. Without it, every `roles.*` key is ignored and sign-in proceeds.

At each sign-in (`roles.sync` = `always`), or only when the account is created (`jit-only`), the extension picks one role:

1. The first `roles.map` entry whose claim value appears in `roles.claim`, in the order the claim lists its values.
2. Otherwise, with `roles.infer` on, the first claim value that exactly names an existing RBAC role.
3. Otherwise `roles.default`.

![Roles claim, default role, synchronization, inference, linked accounts, and mappings](images/settings-roles-section.png)

Explicit mappings always beat inference, so the two compose: infer the bulk of roles from well-named groups, map the exceptions. Leave `roles.infer` off unless the claim is curated, because any value that matches a role name grants it, `Administrator` included.

Rules that always hold:

- A user whose claims resolve to no role gets `roles.default`. Revoking someone's group at the provider therefore takes effect at their next sign-in.
- A mapped role that RBAC does not know leaves the role unchanged and logs a warning naming it.
- The extension never demotes the last remaining administrator.
- RBAC being absent, not ready, or failing never blocks a sign-in; role sync is best effort and says so in the log.
- RBAC holds one role per user, so the extension assigns one.

### The claim must be in the ID token

This is the mistake behind almost every "roles are being ignored" report. The extension validates and reads the **ID token**, and most providers put group and role claims only in the **access token** unless told otherwise. A mapping that looks right then yields `roles.default` for everyone.

Each provider guide shows exactly which switch adds the claim to the ID token. Raise `org.openintegrationengine.plugins.oidc` to `DEBUG` in the engine's log4j configuration when diagnosing it. A default-role decision logs the claim name and values it received, and an actual role change logs the assigned role. Decisions that leave an already-correct mapped role unchanged do not write a line.

### Nested claims

`roles.claim` accepts a dotted path: Keycloak realm roles live at `realm_access.roles` and client roles at `resource_access.<client-id>.roles`. A claim whose literal name contains dots (or slashes, as Auth0's namespaced claims do) is matched as a whole first, so `https://example.com/roles` works as written.

## SSO-managed accounts and local passwords

An account bound to a provider subject belongs to the provider. While SSO is active, such an account cannot sign in with an engine password, whoever set one; the attempt is refused with *This account signs in through SSO.* This is what makes deprovisioning at the provider effective: removing a user there blocks their next sign-in, and no engine password set by them or for them keeps a way in.

Two exceptions, both deliberate:

- **Linked accounts** keep their local password, because the operator chose to let them use both.
- **When SSO is off** (the policy is disabled, or the emergency switch `OIE_OIDC_DISABLED` is set), local passwords work for every account. This is the break-glass path: if the provider is down or misconfigured, switch SSO off and sign in locally.

Accounts that have never signed in through SSO are unaffected.

## Deprovisioning

Removing a user at the provider is enforced at their next sign-in. It does not end an open engine session, does not disable or delete the engine account, and nothing sweeps for accounts whose provider identity has gone. Remove the engine user as well when someone leaves.

| Situation | What happens |
|---|---|
| User removed at the provider | Next SSO sign-in fails at the provider. A local password on the account is refused while SSO is active, unless the account remains in `linked-accounts`. |
| User's group removed at the provider | Next sign-in assigns `roles.default` (with `roles.sync` = `always`). |
| User renamed at the provider | The engine account is renamed to match. |
| Account deleted in the engine | With provisioning on, the next sign-in recreates it and resolves its role from the current claims, mappings, inference setting, and default. |

## Multi-factor authentication

Any second factor demanded by an engine MFA extension applies to SSO sign-ins exactly as to password sign-ins, because the ticket is redeemed through the ordinary login path. If the provider already enforces MFA, you may prefer to exempt SSO users at the engine, which is the MFA extension's decision to offer.
