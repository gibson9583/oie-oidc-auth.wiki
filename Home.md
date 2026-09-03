# OIE OIDC Authentication

Single sign-on for the [Open Integration Engine](https://github.com/OpenIntegrationEngine/engine) web administrator, through any OpenID Connect provider: Keycloak, Microsoft Entra ID, Okta, AWS Cognito, Auth0, and others.

The extension runs **inside the engine**. It sends the browser to your identity provider, exchanges the returned code using the client secret, validates the ID token, creates or finds the matching engine user, assigns their role in the [role-based access control extension](https://github.com/gibson9583/oie-rbac), and signs them in through the engine's ordinary login path. Every session, audit event, and second factor is exactly what a password sign-in gets, under the real person's name.

**One place to configure.** Everything lives under **Settings → OIDC Authentication** in the web administrator, stored in the engine's own database. The web administrator itself holds no provider settings and no secret, so the same setup works in every deployment of it.

![The login card offering SSO](images/login-card-sso.png)

## Where to start

1. **[[Installation]]** — get the extension onto the engine and confirm it loaded.
2. **[[Configuration]]** — the settings tab, every policy key, and operator overrides.
3. **A provider guide** — [[Provider-Keycloak]], [[Provider-Microsoft-Entra-ID]], [[Provider-Okta]], [[Provider-AWS-Cognito]]. Each ends with a complete example policy.
4. **[[Users-and-Roles]]** — how identities become engine users, and how provider groups become engine roles.

When something does not work, **[[Troubleshooting]]** maps symptoms to causes. **[[How-Sign-In-Works]]** explains the flow step by step, and **[[Security-and-Limitations]]** states what is and is not protected.

## At a glance

```mermaid
flowchart LR
    B[Browser] -- 1 sign in --> W[Web administrator]
    W -- 2 start --> E[Engine + OIDC extension]
    E -- 3 provider URL --> B
    B -- 4 authenticate --> P[Identity provider]
    P -- 5 code --> B
    B -- 6 code + state --> E
    E -- 7 exchange code, validate ID token --> P
    E -- 8 one-time ticket --> B
    B -- 9 ordinary login with the ticket --> E
```

The browser never sees the ID token or the client secret. The engine does every check itself: state, nonce, PKCE, signature, issuer, audience, lifetime, and replay.

## Requirements

| Component | Version |
|---|---|
| Open Integration Engine | 4.6.0 |
| OIE web administrator | 0.9.0 or newer |
| Role-based access control extension | 1.1.3 or newer; required for any role mapping and strongly advised before enabling provisioning. Earlier releases let any role read every plugin's stored properties through the engine's generic properties endpoint. |
| Identity provider | any OpenID Connect provider with discovery and a confidential client |

## Release

Current release: **1.0.1**, a security release; upgrade from 1.0.0 as soon as possible and read [[Installation]] first. Changelog: [RELEASE-NOTES-1.0.1.md](https://github.com/gibson9583/oie-oidc-auth/blob/main/RELEASE-NOTES-1.0.1.md). Source, issues, and the README are in the [repository](https://github.com/gibson9583/oie-oidc-auth).
