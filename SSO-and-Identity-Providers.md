# SSO & Identity Providers (Authentik, Authelia, Keycloak, Pocket ID & Cloudflare Access)

StoryDeck Core supports Single Sign-On (SSO) through **Reverse-Proxy ForwardAuth** and **OpenID Connect (OIDC) Auto-Discovery**, allowing parents and household members to sign in using **Authentik**, **Authelia**, **Keycloak**, **Pocket ID**, **Cloudflare Access**, or any generic OpenID Connect / reverse-proxy identity provider.

Configure all SSO settings in **Admin Console → Users & Access (`/admin#users`)** under the collapsible **🛡️ SSO & Identity Provider** card.

> [!NOTE]
> **Unified Household Login (`/login`) & Role-Aware Redirects:**  
> When SSO or OIDC is active, the primary sign-in page (`/login`, with `/admin/login` kept as an alias) dynamically displays a **Sign in with [Provider]** button alongside local credentials. After authentication, non-admin household accounts (`member` / `guest`) are automatically routed to the Parent Portal (`/`), while `admin` / `super_admin` users are routed to `/admin` when requested (or `/` when signing in for portal access).

---

## 1. Choosing ForwardAuth vs. OIDC

You only need **one** SSO method enabled (enabling both triggers a warning because trusted ForwardAuth headers take precedence):

| Method | Best For | Key Consideration |
| :--- | :--- | :--- |
| **Reverse-Proxy ForwardAuth** | Homelabs already using **Cloudflare Access**, **Authentik Proxy Provider (Outpost)**, or **Authelia `auth_request`** across NPM / Traefik / Caddy. | You **must** bypass `/s/*` (Yoto audio streams & icons) and `/api/device*` (ESP32 Touch) at your proxy so hardware isn't redirected to a login screen. |
| **OpenID Connect (OIDC)** | Cleanest setup for **Authentik** or **Authelia** without complex proxy path exclusions. | Uses your provider's public `/.well-known/openid-configuration` Auto-Discovery URL; reverse proxy stays a simple pass-through. |

---

## 2. How User Matching & Role Mapping Work (Universal Policy)

Under **Universal SSO Identity & Role Policy** in `/admin#users`:
1. **Permanent Subject / UID Binding:** Once an account logs in via SSO, StoryDeck Core permanently binds it to the provider's immutable Subject/UID (so changing a display name or email later never breaks or hijacks the account).
2. **Auto-Link Existing Accounts (`Email → Username`):** On first SSO login, if no account is bound to that UID yet, Core checks unbound local accounts by **email** first, then **username**, and binds the UID automatically.
3. **Auto-Add Unmatched SSO Users:** If neither UID, email, nor username matches an existing account, Core creates a new user automatically with the **Unmapped SSO User Role** (`member` by default).
4. **Group-Based Role Mapping:** Set **Admin Group Name (Optional)** (e.g., `storydeck-admins`) to grant `admin`, and **Member Group Name (Optional)** (e.g., `storydeck-members`) to grant `member` when your **Unmapped SSO User Role** is set to `guest`.
5. **Live Proxy Diagnostics:** Inside the Reverse-Proxy ForwardAuth section, click **🔍 Check Proxy Headers** to verify that your reverse proxy's peer IP is trusted (use `/32` for the exact proxy IP, never a broad `/16` LAN subnet) and see which `X-authentik-*` / `Remote-*` headers are arriving on the request.

---

## 3. Authentik Setup

### Option A: Authentik OpenID Connect (OIDC Auto-Discovery)
1. In **Authentik Admin → Applications → Providers**, click **Create → OAuth2/OpenID Provider**:
   - **Name:** `StoryDeck Core`
   - **Client type:** `Confidential` *(recommended — Client Secret required)* or `Public` *(PKCE `S256` is always sent during the Authorization Code flow)*
   - **Redirect URIs / Origins:** Paste the **OIDC Callback URI** copied from StoryDeck Core (`/admin#users`), e.g.:
     ```text
     https://storydeck.yourdomain.com/api/auth/oidc/callback
     ```
   - **Scopes:** `openid`, `email`, `profile`, `groups` *(required for group-based role mapping)*
2. Create an **Application** in Authentik (e.g., slug `storydeck`) and attach the provider.
3. Copy the **Client ID**, **Client Secret** *(for Confidential clients)*, and **OpenID Configuration URL**:
   ```text
   https://<authentik-domain>/application/o/storydeck/.well-known/openid-configuration
   ```
   *(Use your public/browser-reachable Authentik domain — not an internal Docker service name — so browser redirects succeed. You can also paste the Issuer URL ending in `/` and Core will append `.well-known/openid-configuration` automatically.)*
4. In StoryDeck Core (**Admin → Users & Access → SSO & Identity Provider**):
   - Set **Identity Provider Name** to `Authentik`.
   - Under **OpenID Connect (OIDC) Auto-Discovery**, toggle **Enabled** on, paste the Discovery URL, **Client ID**, and **Client Secret**, and click **🔍 Test Auto-Discovery**.
   - Core verifies the endpoints and automatically fills **SSO Logout Redirect URL** if blank. Under **Suggested Logout Return URI**, copy `https://storydeck.yourdomain.com/login` (or click **↩️ Use Site Return URI**) into your identity provider's allowed post-logout redirect URIs so signing out returns users cleanly to StoryDeck instead of staying on the IdP portal — Core automatically passes `post_logout_redirect_uri` and `id_token_hint` to external OIDC `end_session_endpoint` URLs on logout. Click **💾 Save Access & SSO Settings**.

### Option B: Authentik Reverse-Proxy ForwardAuth (NPM / Traefik / Caddy)
1. In **Authentik Admin → Applications → Providers**, create a **Proxy Provider** in **Forward auth (single application)** mode for `https://storydeck.yourdomain.com`.
2. In **Unauthenticated Paths**, add:
   ```text
   ^/s/.*
   ^/health$
   ^/api/devices/.*
   ^/api/device/.*
   ```
   *(Ensures Yoto Players and ESP32 Touch controllers are never blocked by the Authentik login wall.)*
3. Attach the Proxy Provider to your Authentik Outpost and configure your reverse proxy (NPM/Traefik/Caddy) using Authentik's generated ForwardAuth snippet.
4. In StoryDeck Core:
   - Ensure your reverse proxy's IP/CIDR is listed in `TRUSTED_PROXIES` (`.env`) or **Additional Trusted Proxy IPs / CIDRs** in `/admin#users`.
   - Toggle **Reverse-Proxy ForwardAuth** to **Active**.
   - Default headers under **⚙️ Header Mapping Settings** already match Authentik:
     - **Subject / UID:** `X-authentik-uid`
     - **Username:** `X-authentik-username`
     - **Email:** `X-authentik-email`
     - **Display Name:** `X-authentik-name`
     - **Groups:** `X-authentik-groups`
   - Click **💾 Save Access & SSO Settings**.

---

## 4. Authelia Setup

### Option A: Authelia Reverse-Proxy ForwardAuth
1. In your Authelia `access_control` rules, add a `bypass` rule for `/s/*`, `/health`, `/api/devices/*`, and `/api/device/*`, and a `one_factor` or `two_factor` rule for `storydeck.yourdomain.com`.
2. In StoryDeck Core (**Admin → Users & Access → SSO & Identity Provider**):
   - Set **Identity Provider Name** to `Authelia`.
   - Toggle **Reverse-Proxy ForwardAuth** to **Active** and ensure your proxy IP/CIDR is in **Trusted Proxies**.
   - Expand **⚙️ Header Mapping Settings** and set:
     - **Subject / UID:** `Remote-User` *(or `Remote-Sub` if configured)*
     - **Username:** `Remote-User`
     - **Email:** `Remote-Email`
     - **Display Name:** `Remote-Name`
     - **Groups:** `Remote-Groups`
   - Click **💾 Save Access & SSO Settings**.

### Option B: Authelia OpenID Connect (OIDC)
1. Register a client in Authelia's `identity_providers.oidc.clients` with redirect URI `https://storydeck.yourdomain.com/api/auth/oidc/callback`.
2. In StoryDeck Core, enter `https://<authelia-domain>/.well-known/openid-configuration` (or `https://<authelia-domain>`), your Client ID/Secret, click **🔍 Test Auto-Discovery**, and save.

---

## 5. Cloudflare Access Setup

1. In **Cloudflare Zero Trust → Access → Applications**, create a **Self-hosted** application for `storydeck.yourdomain.com`.
2. Add a **Bypass** policy specifically for path `/s/*` (see **[Reverse Proxy & SSL Publishing](Reverse-Proxy-&-SSL-Publishing)** for full Cloudflare Tunnel details).
3. In StoryDeck Core (**Admin → Users & Access → SSO & Identity Provider**):
   - Set **Identity Provider Name** to `Cloudflare Access`.
   - Toggle **Reverse-Proxy ForwardAuth** to **Active** and add your `cloudflared` tunnel peer IP/CIDR to **Trusted Proxies**.
   - Expand **⚙️ Header Mapping Settings** and set **Email Header** to `Cf-Access-Authenticated-User-Email`.
   - Click **💾 Save Access & SSO Settings**.

---

## 🔗 Related Guides
- **[Reverse Proxy & SSL Publishing](Reverse-Proxy-&-SSL-Publishing):** Cloudflare Tunnels, NGINX Proxy Manager, and `/s/*` public stream routing.
- **[Web Admin Portal User Guide](Admin-Portal-User-Guide):** Managing household accounts, Primary Super Admin protection, and Trusted LAN / Sitter access.
