# Yoto Developer App & OAuth Authentication Setup (StoryDeck Core)

> [!IMPORTANT]
> **Consolidated Core Integration:**  
> StoryDeck Core directly embeds Yoto OAuth 2.0 PKCE authentication, thread-safe refresh token rotation (`_token_lock`), native MQTT telemetry (`YotoMqttBridge`), offline playlist uploads, and live `ffmpeg` MP3 streaming (`core/bridge/`). Linking your Yoto Developer Public Client directly in Core handles both Yoto-only and Audiobookshelf + Yoto households in a single container.

To allow **StoryDeck Core** to discover your household Yoto players, query commercial and Make Your Own (MYO) cards, stream Audiobookshelf tracks to Yoto hardware, and dispatch playback commands, register a free developer application with Yoto and perform an initial OAuth authorization.

---

## 🔒 1. Must StoryDeck Core Be Exposed Externally for OAuth?

### **Short Answer:**
- **No.** StoryDeck Core does **not** need to be exposed to the public internet to authenticate with Yoto or to communicate with your players on your local home network.

### **Why Public Exposure Is Not Required for OAuth:**
1. **OAuth Callbacks happen in your browser, not from Yoto's cloud directly to Core:**
   - In standard OAuth 2.0 PKCE, after you click "Approve" on Yoto's website (`login.yotoplay.com`), Yoto instructs **your browser** (your phone, tablet, or desktop) to redirect to the configured Callback URL.
   - If your callback URL is `http://127.0.0.1:5055/callback`, your browser initiates the HTTP request to that local loopback address. Yoto's cloud servers never make an inbound connection to your home network.
2. **Yoto API Calls (`api.yotoplay.com`) are Outbound:**
   - When StoryDeck Core queries playlists or controls volume, it makes standard **outbound HTTPS requests** to Yoto. Standard home NAT routers and firewalls permit this automatically without opening inbound ports.

---

## 🛠️ 2. Public Client Architecture (Authorization Code + PKCE)

When creating an app on [dashboard.yoto.dev](https://dashboard.yoto.dev), choose **Public Client**:

| Attribute | **Public Client (Required Standard)** |
| :--- | :--- |
| **OAuth Secret** | **None** (Public PKCE clients use SHA-256 code challenge instead of a secret) |
| **Auth Flow** | Authorization Code + PKCE (`S256`) |
| **Token Refresh** | Uses `client_id` + `refresh_token` |
| **Core Support** | **Native** (1-click in-browser flow in **Admin → Settings → Yoto Play Cloud**) |
| **External URL Needed?** | **No** (Works via reverse-proxy HTTPS or local `127.0.0.1` loopback copy-paste) |

> [!CAUTION]
> **Do Not Send a Client Secret on Public Clients:**  
> Yoto Auth0 strictly validates Public Client tokens without a secret. Supplying any client secret value (even a placeholder string) with a Public Client triggers `HTTP 401 access_denied`. Leave any legacy secret field blank when using Core's PKCE workflow.

---

## 📋 3. Step-by-Step: Creating Your Yoto App (dashboard.yoto.dev)

1. Navigate to **[dashboard.yoto.dev](https://dashboard.yoto.dev)** and sign in with the primary Yoto parent account managing your household players.
2. Click **Create Application**.
3. Choose **Public Client**.
4. Set the **Application Name** (e.g., `StoryDeck Core Hub`).
5. Under **Scopes**, select the following:
   - ✅ `family:library:view` (*Required* – View the family library of commercial cards, playlists, and club content)
   - ✅ `user:content:manage` (*Required* – View and manage Make Your Own cards and playlists)
   - ✅ `family:devices:view` (*Required* – Discover players linked to your family and battery/online status)
   - ✅ `family:devices:control` (*Required* – Remotely command Yoto players, start tracks, and control volume)
   - ✅ `offline_access` (*Required* – Retain persistent access via Refresh Token so you don't have to re-login)
   - ℹ️ `user:content:view` *(Included automatically by Yoto)*
   - ℹ️ `user:icons:manage` *(Included automatically by Yoto)*
   - ❌ `family:library:manage` *(Not needed – prevents accidental deletion of library cards)*
   - ❌ `family:devices:manage` *(Not needed – covers Wi-Fi setup and device renaming)*

---

## 🔗 4. Configuring Allowed Callback URLs

> [!IMPORTANT]
> **Understanding Yoto's Security Rule (RFC 8252):**
> Yoto's Auth0 identity service enforces strict OAuth security standards.
> - **Plain HTTP LAN IPs (like `http://<your-server-ip>:5055/...`) are strictly forbidden** by Yoto and will trigger an `invalid_redirect_uri` error.
> - Any non-loopback URL **MUST** be HTTPS (e.g. `https://storydeck.example.com/s/yoto-callback`).
> - For local non-HTTPS setups, you **MUST** use loopback `http://127.0.0.1:...`.

### Configuration Matrix: What Redirect URIs to Enter

Depending on how you access the Core Admin Portal when linking your account, add the matching URIs from `routes/yoto_oauth.py` to **Allowed Callback URLs** on `dashboard.yoto.dev`:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ ARCHITECTURE SCENARIO             │ EXACT ALLOWED CALLBACK URL TO ENTER                 │
├───────────────────────────────────┼────────────────────────────────────────────────────┤
│ 1. External HTTPS Reverse Proxy   │ https://<your-public-domain>/s/yoto-callback       │
│    (Cloudflare Tunnel, NPM,       │ Example:                                           │
│     Caddy, or Traefik)            │ https://storydeck.example.com/s/yoto-callback      │
├───────────────────────────────────┼────────────────────────────────────────────────────┤
│ 2. Localhost Browser Session      │ http://127.0.0.1:5055/s/yoto-callback              │
│    (Opening Admin UI directly on  │                                                    │
│     http://127.0.0.1:5055/admin)  │ (Auto-completes callback via Core web route)       │
├───────────────────────────────────┼────────────────────────────────────────────────────┤
│ 3. Plain HTTP LAN IP Session      │ http://127.0.0.1:8787/callback                     │
│    (Opening Admin via LAN IP      │                                                    │
│     without HTTPS reverse proxy)  │ (Uses the built-in copy-paste fallback helper)     │
└───────────────────────────────────┴────────────────────────────────────────────────────┘
```

> [!TIP]
> **Recommendation:** Enter all three callback patterns (`https://<your-domain>/s/yoto-callback`, `http://127.0.0.1:5055/s/yoto-callback`, and `http://127.0.0.1:8787/callback`) in **Allowed Callback URLs** on `dashboard.yoto.dev`, separated by commas or newlines, so authentication succeeds whether connecting remotely via HTTPS, locally on loopback, or from another LAN device.

---

## 🚀 5. Linking Yoto to StoryDeck Core

Once your application is created on `dashboard.yoto.dev`:

1. Copy your **Client ID** from the Yoto developer dashboard.
2. Open the StoryDeck Core Web Admin dashboard:
   ```
   http://<core-server-ip>:5055/admin#settings
   ```
3. Expand **Yoto Play Cloud (API & OAuth)**.
4. Paste your **Client ID** into **Yoto Client ID** (leave any secret field blank).
5. Click **🔗 Connect Yoto (OAuth)**:
   - If accessing Core over HTTPS or `http://127.0.0.1:5055`, Yoto redirects directly to `/s/yoto-callback` and completes the handshake automatically.
   - If accessing Core over plain HTTP via a LAN IP, Core uses `http://127.0.0.1:8787/callback`. After approving on Yoto, your browser will show an unreached `127.0.0.1:8787` page — copy the full URL from the address bar (e.g. `http://127.0.0.1:8787/callback?code=...&state=...`), paste it into the Core fallback prompt, and click **Complete Login**.
6. StoryDeck Core exchanges the authorization code for a persistent `refresh_token`, saves it to SQLite `system_settings` (`yoto_refresh_token`), immediately starts its embedded MQTT listener, and unlocks the Mobile Parent Portal (`/`).

> [!NOTE]
> **Single-Use Refresh Token Rotation & Lockout Protection:**  
> Yoto Cloud (Auth0) issues single-use refresh tokens and immediately invalidates the previous token on every refresh. StoryDeck Core serializes refreshes under `YotoClient._token_lock` and persists every rotated token to SQLite. If a token is invalidated externally (`invalid_grant`), `GET /api/yoto/auth-status` surfaces the error and locks out interactive controls on `/` until you click **Connect Yoto (OAuth)** in `/admin#settings`. Never share the same active `refresh_token` simultaneously across two separate running instances.

