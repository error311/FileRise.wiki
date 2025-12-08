# OIDC and SSO

FileRise supports local accounts, TOTP 2FA, and modern OpenID Connect (OIDC) providers such as **Auth0**, **Authentik**, and **Keycloak**.

This page covers:

- How to wire your IdP to FileRise
- Auto-provisioning users at first login
- Keeping the **admin** role in sync with an IdP group
- Mapping OIDC groups into **FileRise Pro user groups**
- Using the **OIDC connectivity test** in the admin panel

> ⚠️ **Important:** Use `https://` for real deployments.  
> `http://` is only suitable for local testing and lab setups.

---

## 1. Prerequisites

You’ll need:

- A running FileRise instance (Docker or manual)
- An OIDC provider (e.g. **Keycloak**, **Authentik**, **Auth0**, etc.)
- A client / application configured in your IdP

In FileRise, all OIDC options live under:

> **Admin → OIDC & TOTP**

---

## 2. Basic OIDC configuration

In your IdP:

1. Create a new **OIDC client / application** for FileRise.
2. Set:
   - **Redirect / callback URL**:
     - `https://your-filerise-host/api/auth/auth.php?oidc=callback`
   - Enable standard scopes: `openid profile email` (and `groups`/`roles` if you want group mapping).
3. Note the:
   - **Issuer / base URL** (e.g. `https://idp.example.com/realms/filerise`)
   - **Client ID**
   - **Client Secret**

In FileRise → **Admin → OIDC & TOTP**:

- **OIDC provider URL**  
  Paste the **issuer / base URL** from your IdP  
  (without `/.well-known/openid-configuration`).

- **Client ID / Client Secret**  
  Paste the values from your IdP.  
  After saving once, FileRise will show only “saved” markers; to replace them, click **Replace** next to the field.

- **Redirect URI**  
  Must exactly match what you configured in the IdP  
  (e.g. `https://your-filerise-host/api/auth/auth.php?oidc=callback`).

Save the settings, then use the **Test OIDC discovery** button (see section 5).

---

## 3. Auto-provision users

FileRise can create a local user record automatically on first successful OIDC login.

High level behavior:

- User logs in via OIDC.
- If no matching FileRise account exists:
  - FileRise creates a new local user with that username / email.
- Future logins reuse this account.

This removes the need to pre-seed every user manually in the admin panel.

You still manage **per-folder ACLs** and **user flags** in FileRise the same way; OIDC just handles authentication and basic identity.

(Any toggle / UI label you expose for auto-provisioning in the future can be documented here, e.g. “Auto-create users from OIDC logins”.)

---

## 4. IdP-driven admin role

You can designate an IdP group (for example `filerise-admin`) as the **FileRise admin group**.

Behavior:

- Any user in the configured IdP admin group is treated as an **admin** in FileRise.
- If you remove a user from that group in your IdP, FileRise will **remove their admin flag** on the next OIDC login.
- The IdP becomes the **source of truth** for who is an admin.

Recommended pattern:

1. In your IdP, create a group like `filerise-admin`.
2. Add the people who should be FileRise admins.
3. In FileRise’s OIDC config, set the corresponding claim / group name to use.
4. Log in once as a member to verify you land as an admin.

You can still have a local `admin` user as a “break glass” account, but day-to-day admin membership should be managed from your IdP.

---

## 5. Pro: OIDC groups → FileRise Pro user groups

> 🔒 This feature requires **FileRise Pro** (user groups enabled).

If your IdP exposes user **groups** in the ID token / userinfo response, FileRise can map those into **FileRise Pro user groups** automatically.

### 5.1. What happens on login

When a Pro-enabled FileRise instance receives an OIDC login:

1. FileRise reads the configured group claim (for example a `groups` claim from Keycloak / Authentik).
2. Each group is normalized into a **slug** (e.g. `\frp_staff` → `frp_staff`).
3. For each slug:
   - If a FileRise Pro group with that name doesn’t exist, it is **created**.
   - The logging-in user is added as a **member** of that group.
   - Group membership is updated on subsequent logins (add/remove).

This means:

- Your IdP remains the place where you manage **who belongs to which group**.
- FileRise keeps its own group list in sync based on those OIDC logins.

### 5.2. Granting folder access to OIDC-backed groups

Once groups exist in FileRise:

1. Open **Admin → User Groups**.
2. Pick a group that came from OIDC (e.g. `frp_staff`).
3. Click **Edit folder access**.
4. Use the folder ACL UI to grant capabilities (View, Upload, Manage, Share, etc.) for that group.

All members of that group (as defined in your IdP) will now inherit those folder permissions, without you needing to set ACLs user-by-user.

> 🔁 Group access is **additive**: group grants add to any per-user ACLs; they never reduce access.

---

## 6. OIDC connectivity test (Admin UI)

In **Admin → OIDC & TOTP**, FileRise exposes a **Quick OIDC connectivity test**:

- Button: **Test OIDC discovery**
- It calls your provider’s:
  - `/.well-known/openid-configuration` endpoint
- On success, it shows:
  - `issuer`
  - `authorization_endpoint`
  - `userinfo_endpoint`
- On failure, it surfaces a readable error message.

Usage tips:

- **Save** your OIDC configuration first, then run the test.
- Use this to confirm network connectivity, DNS, and basic issuer correctness before debugging the full login flow.

> ⚠️ **Security note**  
> Always use `https://` URLs for production IdPs.  
> `http://` is intended only for **local development** or lab environments where you control the network and understand the risks.

---

## 7. TOTP 2FA

OIDC integrates cleanly with FileRise’s existing TOTP 2FA:

- Local users can enable TOTP 2FA independent of OIDC.
- If you prefer the IdP to own MFA entirely, you can:
  - Enforce MFA at the IdP level, and
  - Optionally disable the built-in login form in FileRise so all access goes through OIDC or a trusted reverse proxy.

See the **TOTP / 2FA** section of the admin panel for details.

---

## 8. Disabling built-in logins (advanced)

In some setups, you may want to:

- Force all users through OIDC, or
- Authenticate users at a reverse proxy and only pass an authenticated header to FileRise.

Under **Admin → Login options** you can:

- Disable the built-in username/password login form.
- Disable HTTP Basic auth.
- Enable an “auth header only” mode where FileRise trusts a header like `X-Remote-User` from a front-end proxy.

Only enable these options if you fully understand your proxy / IdP setup and have tested admin access paths.

---

## 9. Troubleshooting

Common issues:

- **Login works, but OIDC test fails**  
  - Often caused by different URLs or hostnames used between browser and server side.  
  - Make sure the provider URL, redirect URI, and proxy configuration are consistent.

- **Groups not appearing in FileRise Pro**  
  - Verify that your IdP is actually sending the expected `groups` (or similar) claim.  
  - Confirm the claim name and any prefix/suffix filter you configured in FileRise.

- **Admin role not updating**  
  - Check that the user’s IdP group membership matches the configured “admin group” name.  
  - Have the user log out and back in to let FileRise re-sync.

If problems persist, open an issue on GitHub with:

- Your IdP type and version
- A redacted example of the OIDC `userinfo` / ID token claims
- Any relevant FileRise logs (with secrets removed)