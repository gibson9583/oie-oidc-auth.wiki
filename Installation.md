# Installation

## Before you begin

You need:

- An **Open Integration Engine 4.6.0** installation you can restart.
- The **OIE web administrator** deployed and reachable by browsers at a fixed address. Write that address down; it becomes the *web administrator URL* in the policy, and the redirect URI you register at the provider is built from it.
- A **confidential client** at your identity provider, with a client ID and a client secret. The provider guides walk through creating one: [[Provider-Keycloak]], [[Provider-Microsoft-Entra-ID]], [[Provider-Okta]], [[Provider-AWS-Cognito]].
- The **role-based access control (RBAC) extension**, 1.1.3 or newer, if you want provider groups to become engine roles. Install it first. Without RBAC the engine has no permission model, and any user this extension provisions holds full administrative access.

## Get the extension

Download `oidcauth-<version>.zip` from the [releases page](https://github.com/gibson9583/oie-oidc-auth/releases), or build it yourself with Java 17 against an engine installation:

```sh
OIE_HOME=/path/to/oie mvn clean package
# → target/oidcauth-1.0.1.zip
```

The build compiles against the engine's own jars in `OIE_HOME/server-lib`, runs the test suite, and bundles the settings tab.

## Install

Either install the zip through the Administrator (**Extensions → Install Extension from File**), or extract it by hand:

```sh
cd /path/to/oie
unzip oidcauth-1.0.1.zip -d extensions/
# → extensions/oidcauth/
```

Then restart the engine. Extensions load at startup only.

## Verify it loaded

Look for one line in the engine log (`logs/mirth.log`) that begins `OIDC authentication is`. It always says which of four states the extension is in:

| Log line | Meaning |
|---|---|
| `OIDC authentication is ACTIVE for <discovery-url> (client <id>). JIT provisioning …; role sync …` | The policy parsed and SSO is offered. |
| `OIDC authentication is disabled (policy key 'enabled' is false)` | Loaded, switched off in the policy. This is the state after a fresh install. |
| `OIDC authentication is SWITCHED OFF by OIE_OIDC_DISABLED …` | Loaded, but the emergency switch is set. |
| `OIDC authentication is not configured: <reason>` | Loaded, but the stored policy was rejected. The reason names the key. |

No such line means the extension did not load at all. Check that the directory is `extensions/oidcauth` with `plugin.xml` directly inside it.

The same line is written again every time the policy is saved, so it doubles as confirmation that a save took.

## Permissions

The extension registers one permission, **`manageOIDC`** (*OIDC Authentication → Allows viewing, testing, and changing OIDC authentication policy*).

- With RBAC installed, holders of the **admin role** carry it implicitly, like every extension permission. Do not try to tick it on the admin role; that role is read-only in the role editor by design.
- Grant `manageOIDC` explicitly only to non-admin roles that should manage SSO policy. Whoever holds it can repoint the engine at any identity provider, so treat it like user management.
- Without RBAC, any signed-in user can open the tab.

The **Settings → OIDC Authentication** tab appears only for users the engine lets read the policy.

## Upgrading

Copy the new zip over the old directory (or reinstall through the Administrator) and restart. Stored policy is kept; keys that are new in the release are merged in at their defaults.

**From 1.0.0 to 1.0.1:** 1.0.0 stored the client secret in the clear, and 1.0.1 refuses it. SSO is off after the restart until the secret is entered again under **Settings → OIDC Authentication** and saved, after which it is stored encrypted. If the tab cannot be reached, set `OIE_OIDC_CLIENT_SECRET` in the engine's environment. Upgrade the RBAC extension to 1.1.3 at the same time; until then any role can read the (now encrypted) stored properties and rewrite the policy.

The policy is validated again on load. After an upgrade that adds required keys, the log may say `OIDC authentication is not configured: client-secret is required` until you open the tab and fill them in. The tab shows the rejection at the top so it is not mistaken for a working setup. Until it is fixed, the login card offers local sign-in only.

## Uninstalling

Remove `extensions/oidcauth` and restart. Engine users created by provisioning remain and can be given passwords or deleted like any other account; their `issuer#subject` binding is stored as a user preference and is harmless without the extension.

Next: [[Configuration]].
