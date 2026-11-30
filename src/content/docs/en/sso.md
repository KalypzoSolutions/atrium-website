---
title: Sign-in with external providers (SSO)
description: Sign in with Google, Microsoft, Discord, GitHub, GitLab or your own OIDC provider such as Keycloak – set up, link accounts, understand errors.
order: 11.5
section: Administration
source: docs/security.md
---

<script>
	import DocShot from '$lib/components/docs/DocShot.svelte';
</script>

Besides email and password, people can also sign in through an **external provider** (single sign-on). Atrium supports:

| Provider | Typical for |
|---|---|
| **Google** | Google Workspace and Gmail accounts |
| **Microsoft** | Microsoft 365 / Entra ID (with tenant) and personal Microsoft accounts |
| **Discord** | communities that already organise on Discord |
| **GitHub** | developer teams |
| **GitLab** | gitlab.com or your own GitLab instance |
| **Custom OIDC providers** | Keycloak, Authentik, Entra ID, Okta and any other OpenID Connect service – as many as you like |

> **Note:** Sign-in with external providers is part of the core from the version with [PR #15](https://github.com/KalypzoSolutions/kalypzo-atrium/pull/15) onwards. Older versions do not show the **Sign-in** tab.

## How it works

- **No self-registration.** Accounts are still created by administrators (see [Users, roles and permissions](/en/docs/users-roles)). A provider sign-in only leads into an **existing** account.
- **Linking via the email address.** On the first sign-in through a provider, Atrium links the account automatically if the provider reports **the same email address as verified**. Unknown addresses are rejected.
- **Two-factor still applies.** If an account has two-factor authentication turned on, Atrium asks for the code after the provider sign-in as well.
- **The password stays valid.** Provider sign-in is an additional way in; password and QR code sign-in keep working.

## Requirements

- The **`core.auth.manage`** permission (“Manage sign-in providers”). It is **privileged**: a misconfigured custom OIDC provider could claim any email address as verified and thus lead into other people's accounts. That is why only administrators can grant it; the **Administrator** role has it automatically. Without it, the page is read-only.
- **`ORIGIN`** must be the public address of your instance (e.g. `https://atrium.example.org`), because it forms the callback URL you register with the provider (see [Configuration](/en/docs/configuration)).
- An **app registration with the provider** (OAuth client) with client ID and client secret.

## Setting up a provider

1. Open **Administration → Settings → Sign-in**.
2. In the provider's card, copy the **callback URL** (button next to the field). It looks like `https://<your-domain>/api/auth/callback/<provider>`.
3. Create an OAuth client with the provider and register the callback URL there (table below).
4. Enter the **client ID** and **client secret** in the card. For Microsoft optionally the **tenant**, for GitLab optionally your own **GitLab instance**.
5. Turn on **Active** and click **Save**. The change applies immediately, no restart needed.

<DocShot name="33e-sso-enable" lang="en" />

Afterwards the card shows “Stored. Leave empty to keep it.” below the secret field: the secret is stored encrypted and never shown again. To change it, enter a new one; **Remove stored secret** deletes it. If you change the client ID (or tenant or GitLab instance), Atrium discards the old secret – enter it again.

<DocShot name="33-sso-settings" lang="en" crop="900" />

### Where to create the OAuth client

| Provider | Where | Register the callback URL as |
|---|---|---|
| Google | Google Cloud Console → **APIs & Services → Credentials → OAuth client ID** (type “Web application”) | “Authorized redirect URI” |
| Microsoft | Microsoft Entra admin center → **App registrations → New registration** (platform “Web”), secret under **Certificates & secrets** | “Redirect URI” |
| Discord | Discord Developer Portal → **Applications → OAuth2** | “Redirects” |
| GitHub | GitHub → **Settings → Developer settings → OAuth Apps** | “Authorization callback URL” |
| GitLab | GitLab → **Preferences → Applications** (or the Admin area), scope `read_user` | “Redirect URI” |

**Microsoft tenant:** Enter your organisation's tenant ID so that only accounts from your directory can sign in. `common` allows all accounts, `organizations` only work or school accounts, `consumers` only personal Microsoft accounts.

## Custom OIDC providers

For Keycloak, Authentik, Okta, Zitadel and the like, click **Add provider** under **Custom OIDC providers**:

| Field | Content |
|---|---|
| **Name** | shown on the button on the sign-in page, e.g. “Keycloak” |
| **Discovery URL** | address of `/.well-known/openid-configuration`, **https only** |
| **Client ID** | from the client at the provider |
| **Client secret** | leave empty for public clients (PKCE) |
| **Scopes** | pre-filled with `openid email profile`, separated by spaces |
| **Icon** | symbol on the sign-in button, chosen from the icon library; a key if none is selected |
| **Button label** | custom text for the button, e.g. “Sign in with club account”; empty = “Continue with &lt;name&gt;” |
| **Groups claim** | where the groups for the [role mapping](#taking-over-roles-from-the-provider) come from (see below) |

The **preview** in the dialog shows the button exactly as it appears on the sign-in page.

<DocShot name="33b-sso-oidc-dialog" lang="en" />

After saving, the row shows the callback URL (`…/api/auth/callback/oidc-<id>`) to register as redirect URI in the client at the provider. Atrium fetches the discovery URL when saving and at startup (5-second timeout). If it cannot be reached, the row shows **Unreachable** and no button appears on the sign-in page – until the next save or restart.

The provider must report the email address in the ID token as verified (`email_verified`). In Keycloak this means the person's email address is marked as verified in the realm.

## Taking over roles from the provider

Atrium can assign roles automatically – depending on which **group**, **team** or **Discord server role** a person has at the provider. Every provider card (except Google) and the custom OIDC dialog have a section **Take over roles from the provider**: each row holds a **value at the provider** and the **role** in Atrium.

| Provider | Value at the provider | Also required |
|---|---|---|
| **Discord** | ID of a server role, or the **server ID** itself for “every member of the server” | Field **Discord server ID** in the card |
| **GitHub** | Organisation (`my-org`) or team (`my-org/team-slug`) | The organisation must grant the OAuth app access (organisation → Settings → Third-party access) |
| **GitLab** | Group path, e.g. `my-group/subgroup` | – |
| **Microsoft** | Group object ID or app role | In Entra, enable the groups claim under **Token configuration** or create and assign **App roles** |
| **Custom OIDC provider** | Value from the **groups claim**, e.g. `/board` | The provider must put the claim into the ID token or userinfo |
| Google | – | Not possible (groups are only available through the Google Workspace Admin API) |

<DocShot name="33g-sso-discord-roles" lang="en" />

**Finding Discord IDs:** enable **Developer Mode** in Discord under **Settings → Advanced**. Afterwards a right-click on the server or on a role (Server Settings → Roles) copies its ID.

**Groups claim for custom OIDC providers:** empty means `groups`. Write nested claims with a dot, e.g. `realm_access.roles` for Keycloak realm roles. In Keycloak, a mapper of type “Group Membership” (token claim name `groups`) delivers groups as paths such as `/board`.

<DocShot name="33f-sso-oidc-roles" lang="en" />

### How syncing works

- **On every sign-in** through the provider (and when linking in the profile) Atrium fetches the current groups or roles. Matching roles are assigned, roles that no longer match are removed. Case does not matter.
- **Manually assigned roles stay untouched.** If someone has a role both manually and via the provider, it stays even when the group at the provider goes away.
- **Provider unreachable?** The previous roles stay; sign-in still works.
- **Mapping removed or provider disabled:** the roles granted through it are removed as soon as you save. When a person unlinks the provider in their profile, its roles are removed as well.
- **No privilege escalation:** only someone who holds all permissions of a role can newly map it.
- **Additional permission at the provider:** as soon as mappings exist, Atrium requests more access (Discord `guilds.members.read`, GitHub `read:org`, GitLab `openid`). People confirm this once on their next sign-in.

> **Note:** Roles from the provider and the button icon and label are available from the core version with [PR #20](https://github.com/KalypzoSolutions/kalypzo-atrium/pull/20) onwards.

## Signing in

Every active provider gets a **Continue with …** button on the sign-in page – for custom OIDC providers with the chosen icon and, if set, the custom label. A click redirects to the provider; after confirming there, the person lands back in Atrium – with two-factor authentication turned on, at the code step first.

<DocShot name="33c-sso-login" lang="en" />

## Linking and unlinking accounts

Under **Profile → Security → Linked accounts**, everyone links their own account to a provider – even if the email address at the provider is a **different** one, since they are already signed in. A link can be removed there as well.

<DocShot name="33d-sso-profile" lang="en" />

Nobody can remove their **last way to sign in**: without a password, set one first or link another provider. While “act as person” is active, linking and unlinking are blocked.

## Messages on the sign-in page

| Message | Cause | Fix |
|---|---|---|
| There is no account for this email address | The provider reports an address that has no account in Atrium | Create the account in the administration or sign in with the matching address |
| The provider did not verify the email address | The provider does not report the address as verified | Sign in with your password and link the account in your profile |
| Sign-in with the provider failed | e.g. wrong secret, callback URL registered incorrectly with the provider, provider unreachable | Check client ID, secret and callback URL; details in the audit log |
| Maintenance mode: only authorised accounts can sign in right now | [Maintenance mode](/en/docs/maintenance) is on | Applies to all sign-in methods alike |

## Privacy and audit log

- When signing in, the person's browser is redirected to the provider – so the provider sees their IP address. Atrium receives email address, name, profile picture and an identifier from the provider. Include the providers you use in your privacy policy; for providers outside the EU, check the legal basis for the transfer.
- The [audit log](/en/docs/privacy) records sign-ins with the provider used, failed attempts with an error code, and linking and unlinking of accounts.

## Next steps

- [Users, roles and permissions](/en/docs/users-roles): create accounts, grant the `core.auth.manage` permission
- [Security](/en/docs/security): two-factor authentication and hardening checklist
- [Settings](/en/docs/settings): the other tabs under Administration → Settings
