# Reverse Proxy & SSL Publishing (StoryDeck Core)

This guide explains how to securely expose **StoryDeck Core (`:5055`)** behind an HTTPS domain so physical Yoto Players can stream Audiobookshelf tracks and display 16×16 chapter icons while traveling outside your home network, and so browser Yoto OAuth callbacks resolve cleanly—without exposing administrative endpoints to the public internet.

---

## 🔒 1. Public Stream Zone vs. Private Control Zone

When a Yoto Player plays a streamed Audiobookshelf card, it connects directly to the stream URL registered in the playlist. Away from home Wi-Fi (car hotspots, hotels, family visits), players **cannot** reach private LAN IP addresses and require valid **HTTPS SSL**.

StoryDeck Core separates routes into two distinct security zones on TCP port `5055`:

| Zone | URL Prefixes | Public Access Needed? | Purpose |
| :--- | :--- | :---: | :--- |
| **Public Media & OAuth Zone** | `/s/health`, `/s/stream/*`, `/s/audio/*`, `/s/icon/*`, `/s/yoto-callback` | **Yes (No auth gate on `/s/*`)** | Yoto Player audio streaming, LED pixel icons, proxy health probe, and OAuth browser callback landing. |
| **Private Portal & Admin Zone** | `/`, `/admin`, `/kiosk/`, `/api/*` | **Keep LAN / VPN / SSO Restricted** | Parent Portal, Web Admin, child profile curation, OTA firmware binary downloads, and API tokens. |

> [!IMPORTANT]
> Never leave `/admin` or unauthenticated `/api/*` endpoints publicly accessible on the open internet. Always gate non-`/s/*` paths behind your VPN, reverse proxy Access Policy / Authentik SSO, or strong Admin credentials.

---

## ☁️ 2. Option A: Cloudflare Tunnels (Zero Open Ports — Recommended)

Cloudflare Tunnels create outbound-only encrypted tunnels without opening router ports:
1. Run `cloudflared` on your Docker host or inside your Compose stack.
2. In **Cloudflare Zero Trust → Networks → Tunnels**, add a Public Hostname:
   - **Hostname:** `storydeck.yourdomain.com`
   - **Service:** `http://storydeck-core:5055` (or `http://<core-server-ip>:5055`)
3. Configure **Cloudflare Access**:
   - Create a **Bypass Policy** specifically for path `/s/*` so physical Yoto hardware can fetch `/s/audio/...` and `/s/icon/...` without SSO OTP prompts.
   - Protect all other paths (`/`, `/admin`, `/api/*`, `/kiosk/*`) with your family email / Identity Provider Access policy (or keep `/api/*` LAN-only if external roaming UI isn't needed).
   - If passing `Cf-Access-Authenticated-User-Email` to Core, include your `cloudflared` peer subnet/IP in Core's `TRUSTED_PROXIES` environment variable.

---

## 🌐 3. Option B: NGINX Proxy Manager (NPM)

### Basic Proxy Host Setup
- **Domain Names:** `storydeck.yourdomain.com`
- **Scheme / Host / Port:** `http` → `storydeck-core` (or `<core-server-ip>`) → `5055`
- **Block Common Exploits:** Enabled
- **Websockets Support:** **OFF** *(StoryDeck Core uses standard HTTP REST and chunked MP3 range streams; enabling WebSockets injects unnecessary directives).*
- **SSL Tab:** Request Let's Encrypt certificate + Force SSL + HTTP/2 Support.

### Streaming Buffer Directives & Sub-Path Protection
In NPM's **Advanced** tab (replace `<lan-subnet-cidr>`, `<vpn-cidr>`, `<docker-bridge-cidr>`, and `<core-server-ip>` with your network values):

```nginx
# 1. Public streaming, icons & OAuth callback for physical Yoto Players
location /s/ {
    proxy_pass http://<core-server-ip>:5055;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Smooth HTTP 206 byte-range audio streaming
    proxy_buffering off;
    proxy_request_buffering off;
    client_max_body_size 100M;
}

# 2. Restrict administrative Web UI & APIs to home LAN / VPN subnets
location /admin {
    allow <lan-subnet-cidr>;
    allow <vpn-cidr>;
    allow <docker-bridge-cidr>;
    deny all;

    proxy_pass http://<core-server-ip>:5055;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

> [!CAUTION]
> **Hairpin NAT, `TRUSTED_PROXIES` & `X-Forwarded-For` Pitfalls:**
> 1. StoryDeck Core's Trusted LAN Sitter check (`get_effective_client_ip()`) and reverse-proxy SSO (`X-authentik-username`, `X-Forwarded-User`) inspect `X-Forwarded-For` **only** when the TCP peer IP is inside `TRUSTED_PROXIES`. Ensure your reverse proxy's Docker or LAN IP is listed in Core's `.env` `TRUSTED_PROXIES`.
> 2. If you restrict `/` or `/api/` by IP in NGINX while browsing your public domain from inside home Wi-Fi, Hairpin NAT or Docker container bridges may make your browser appear as your router gateway or Docker bridge IP—always include `<docker-bridge-cidr>` if applying IP allowlists on `/api/`.

---

## 🔧 4. Automatic Public Stream URL Derivation

Once HTTPS is live and `https://storydeck.yourdomain.com/s/health` returns HTTP `200 OK`:
1. StoryDeck Core automatically derives public `/s/audio/...` stream URLs directly from the incoming request URL (`request.host_url` in `routes/bridge.py`), honoring your reverse proxy's `Host` and `X-Forwarded-Proto: https` headers — no separate `PUBLIC_URL` environment variable is required.
2. Open the Parent Portal via your HTTPS domain (`https://storydeck.yourdomain.com/`) when assigning cards, and add `https://storydeck.yourdomain.com/s/yoto-callback` to **Allowed Callback URLs** in your **[Yoto Developer App](Yoto-Developer-App-&-OAuth-Setup)** so browser OAuth handshakes complete seamlessly!
3. For step-by-step **Authentik**, **Authelia**, and **Cloudflare Access** SSO configuration (both ForwardAuth and OIDC Auto-Discovery), see **[SSO & Identity Providers](SSO-and-Identity-Providers)**.
