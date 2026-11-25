# Troubleshooting & FAQs

This guide provides solutions to common operational friction points, log diagnostic commands, and error resolution procedures for **StoryDeck Core**.

---

## 🔍 1. Log Diagnostics & Inspection

When investigating service issues, review live container logs from your terminal:

```bash
# Follow live container logs:
docker compose logs -f storydeck-core

# Tail the last 150 lines:
docker compose logs --tail=150 storydeck-core

# Filter for errors or warnings:
docker compose logs storydeck-core | grep -E "ERROR|WARNING"
```

### Enabling Debug Logging:
In `docker-compose.yml` or your `.env` file, set:
```yaml
environment:
  - LOG_LEVEL=DEBUG
```
Restart the container (`docker compose restart storydeck-core`) to output full HTTP route request payloads, database queries, and upstream API responses.

---

## ⚠️ 2. Common Issues & Solutions

### 1. Touch Screen Shows "Connecting to Core..." Indefinitely
* **Symptoms:** StoryDeck Touch hardware boots, connects to Wi-Fi, but gets stuck waiting for Core response.
* **Causes:**
  - StoryDeck Core is not running or port 5055 is blocked by a firewall.
  - The Touch device was configured with an incorrect IP or hostname.
  - Cross-VLAN routing is dropping traffic from the IoT network to the Core server.
* **Resolution:**
  1. Verify Core is reachable from a computer on the same Wi-Fi network:
     ```bash
     curl -I http://<core-server-ip>:5055/health
     ```
  2. If running across VLANs, confirm firewall rules permit TCP port `5055`.
  3. Re-enter the Core IP on the Touch device via the initial on-screen pairing menu.

---

### 2. Audiobookshelf Books Show Generic Covers or Missing Art
* **Symptoms:** Card covers in the Web Admin and Touch screen display broken image placeholders.
* **Causes:**
  - The cache volume (`./cache:/app/cache`) has invalid file permissions.
  - Audiobookshelf server token lacks permission to read media items.
* **Resolution:**
  1. Fix directory ownership on the Docker host:
     ```bash
     sudo chown -R 1000:1000 ./cache ./data
     ```
  2. Test fetching a cover directly through Core:
     ```bash
     curl -I "http://<core-server-ip>:5055/api/thumb?type=abs&id=<item_id>"
     ```

---

### 3. Yoto Cloud Returns `401 Unauthorized` / `invalid_grant` or Parent Portal Shows Token Lockout
* **Symptoms:** Yoto MYO cards or players fail to populate, or the Parent Portal (`http://<core-server-ip>:5055/`) blanks controls with a red **`Yoto API Token Disconnected`** lockout banner (`GET /api/yoto/auth-status` returns `invalid_grant`).
* **Causes:**
  - The Yoto single-use OAuth refresh token expired, was rotated externally, or was invalidated by testing with another instance using the same token.
* **Resolution:**
  1. Open the Web Admin dashboard: `http://<core-server-ip>:5055/admin`.
  2. Navigate to **Settings → Yoto Play Cloud** and click **Connect Yoto (OAuth)** to complete a fresh browser PKCE handshake (Core stores the rotated `refresh_token` safely in SQLite under `_token_lock`).
  3. Refresh the Parent Portal — controls automatically unlock once `GET /api/yoto/auth-status` reports connected.

---

### 4. Database Lock Errors (`sqlite3.OperationalError: database is locked`)
* **Symptoms:** Container logs show SQLite locking errors under heavy concurrent requests.
* **Causes:**
  - WAL (Write-Ahead Logging) mode is disabled or database resides on an NFS share that does not support file locking.
* **Resolution:**
  1. **Never store `broker.db` directly on an unoptimized network NFS/SMB mount.** Store database volumes on local NVMe/SSD storage.
  2. Ensure WAL mode is active by running:
     ```bash
     sqlite3 /app/data/broker.db "PRAGMA journal_mode=WAL;"
     ```

---

### 5. Yoto Player Shows Red Cloud Error Icon on Card Insert
* **Symptoms:** Physical Yoto Player displays a red cloud with an exclamation mark when playing a streamed Audiobookshelf MYO card.
* **Causes:** The Yoto Player cannot reach Core's `/s/audio/...` endpoint (for instance when roaming off home Wi-Fi or blocked by reverse-proxy authentication).
* **Resolution:**
  1. Confirm your reverse proxy (Cloudflare Tunnel or NGINX Proxy Manager) leaves `/s/*` open without SSO/PIN gates.
  2. Verify the public health probe succeeds:
     ```bash
     curl -I https://storydeck.yourdomain.com/s/health
     ```
  3. See **[Reverse Proxy & SSL Publishing](Reverse-Proxy-&-SSL-Publishing)** for full proxy configuration rules.

---

### 6. Streamed Audio Pauses or Stutters
* **Symptoms:** Audio stops mid-chapter or fails to buffer cleanly over slow Wi-Fi.
* **Causes:** Slow upstream storage reads, transient home Wi-Fi drops, or two physical Yoto players streaming the exact same card slot concurrently.
* **Resolution:**
  1. In the Parent Portal (`/` → **Cards**), switch that card from `⚡ Streaming` to **`💾 Offline`** (`POST /api/cards/<slot_id>/mode`) so tracks pre-upload to Yoto Cloud and download into the player's flash storage.
  2. Avoid streaming the exact same card slot on two players simultaneously.

---

### 7. Physical Make-Your-Own (MYO) Card Isn't Detected or Stops Matching After Linking in the Yoto App
* **Symptoms:**
  - Inserting a physical MYO card during **`🔗 Pair Physical Card`** shows *"Waiting for a card to be inserted..."* indefinitely, or
  - A previously paired physical MYO card no longer maps to its StoryDeck card slot after you linked a playlist to it in the official Yoto mobile app.
* **Causes:**
  1. **Blank / Uninitialized Card Prerequisite:** Physical Yoto Players only broadcast an MQTT `cardId` when the NFC tag on the card contains a valid Yoto playlist URI. To be pairable in StoryDeck, the card **must have either a custom MYO playlist or the factory default "Make Your Own" guide story (`hMkni`)** on it.
  2. **Yoto App Relinking Overwrites the Card ID:** When you use the official **Yoto mobile app** to link a physical MYO card to a different playlist, the Yoto app writes that new playlist's `cardId` to the physical card's NFC chip—replacing the `yoto_card_id` that StoryDeck previously recorded.
* **Resolution:**
  1. If the card is completely blank or uninitialized, use the official Yoto app once to link any custom MYO playlist (or leave the factory *"Make Your Own"* story on it), then insert it into your Yoto Player and click **`🔗 Pair Physical Card`** in **Portal → Cards**.
  2. If a card was re-linked via the official Yoto mobile app, insert the card into any online Yoto Player, open **Portal → Cards**, and click **`🔄 Re-Pair`** on that card row (or click **`✏️ Edit`** to update the StoryDeck Card ID) so StoryDeck binds the newly written `cardId` and discovers the card again.

---

### 8. Audiobookshelf Auto-Match / Recreate Key Fails for a `root` User (`Matched ABS root user...`)
* **Symptoms:** Clicking **`🔗 Auto-Match ABS`** or **`🔄 Recreate Key`** in **✏️ Profile** (or **Admin → Users & Access**) succeeds for standard `user` and `admin` ABS accounts, but fails when matching your primary `root` Audiobookshelf account.
* **Causes:**
  - Your StoryDeck Core **Master ABS API Key** (`Admin → Settings → Audiobookshelf`) is affiliated with a standard **`admin`** ABS account (e.g., a dedicated `yoto-bridge` admin account) rather than an ABS **`root`** account.
  - Audiobookshelf returns `HTTP 403 Forbidden` on `POST /api/api-keys` (and strips `token` from `GET /api/users`) whenever a non-`root` admin attempts to mint an `"Act on behalf of user"` API key for a `root` account.
* **Resolution:**
  1. **Option A (Recommended):** Generate your StoryDeck Core **Master ABS API Key** from a **`root`** Audiobookshelf account so Core can auto-mint scoped keys for `root`, `admin`, and `user` accounts alike.
  2. **Option B:** In Audiobookshelf (**Settings → API Keys**), manually create an API key for your `root` user and paste it into **✏️ Profile → Advanced: Paste Custom ABS API Key** (`🔍 Detect Key`).
  3. **Option C:** Match your StoryDeck profile to a non-`root` ABS account (`type: "admin"` or `"user"`). *(Note: StoryDeck always mints the new key before revoking the old key, so a failed recreation attempt never deletes an existing working key).*

---

### 9. Yoto Cloud Rejects Playlist Save with `400 Bad Request: body.cardId: Must be alphanumeric... expected string to have exactly 5 characters`
* **Symptoms:** Assigning or playing an Audiobookshelf book logs `Yoto save_stream_playlist failed (400): {"error":{"code":"bad-request","message":"body.cardId: Must be alphanumeric, body.cardId: Too big: expected string to have exactly 5 characters"}}`.
* **Causes:**
  - Yoto Cloud's `POST /content` endpoint only accepts `body.cardId` when updating an existing Yoto Cloud playlist whose ID is a 5-character alphanumeric string (e.g., `7A9bc`). Passing an internal StoryDeck slot identifier (such as `profile_wesley`, `user_1`, or `fleet_a1b2c3d4`) as `body.cardId` is rejected by Yoto's schema validator.
* **Resolution:**
  - StoryDeck Core automatically validates `card_id` via `is_valid_yoto_card_id()` in `clients/yoto/playlists.py` (`len(s) == 5 and s.isalnum()`). When a slot is unpaired or only has an internal `slot_id`, Core omits `body.cardId` on `POST /content` so Yoto Cloud mints a new 5-character `cardId`, and immediately saves that returned 5-character `cardId` onto `bridge_slots.yoto_card_id` (including creating an initial streaming playlist when assigning an unpaired slot in `offline` mode).

### 10. Retail Yoto Card Shows "Playing" in Portal (`0:00 / -0:00`) Without Audio on the Physical Player
* **Symptoms:** Sending a commercial Yoto card (such as *Harry Potter and the Sorcerer's Stone*, `7gGiV`) to a Yoto Player from the Parent Portal shows `Playing` with `0:00` duration in the UI, even after restarting the server, while the physical Yoto Player remains silent.
* **Causes:**
  - Many multi-chapter commercial Yoto cards use **3-digit chapter/track keys** (`"001"`, `"002"`, ..., `"018"`) rather than 2-digit keys (`"01"`).
  - If a start command dispatches `"chapterKey": "01", "trackKey": "01"` to a 3-digit card, the Yoto Player loads the card ID and emits a retained MQTT `EventPatch` with `playbackStatus: "playing"`, `trackLength: 0`, and `position: 0`, then stalls because key `"01"` does not exist in the card manifest.
* **Resolution:**
  - `POST /api/player/play` (`routes/portal_api.py`) now inspects `yoto_client.get_card_detail(card_id)` to extract the card's exact `chapterKey` and `trackKey` (`"001"`, `"002"`, etc.) before dispatching `mqtt.play()`, and `prev`/`next` chapter skip (`core/player_service.py`) preserves the card's key zero-padding width.
  - Additionally, `get_live_players_map()` guards against `trackLength == 0` and `position == 0` when no HTTP stream is active, and the Parent Portal displays a **`⏳ Waiting for Yoto Player confirmation...`** overlay over the cover art until active playback is confirmed.

---

## ❓ 3. Frequently Asked Questions (FAQ)

#### Q: Do I need both StoryDeck Core and a separate Yoto-Audiobookshelf-Bridge container?
**A:** **No — StoryDeck Core integrates the entire streaming, offline upload, and MQTT engine natively** inside `core/bridge/`. Core handles on-the-fly `ffmpeg` MP3 transcoding (`/s/audio/...`), silence-snapped chapter cuts (`QuietSpots`), offline cloud playlist uploads with series-aware LRU pruning, embedded Yoto MQTT telemetry (`YotoMqttBridge`), and bi-directional Audiobookshelf progress sync directly inside one container.

#### Q: Why do my audiobooks play instantly without downloading when switching on the Tablet Kiosk or Parent Portal, but re-download if I reuse the same single physical MYO card?
**A:** **Yoto Player hardware indexes its 16GB–32GB internal flash memory by `cardId`**.
- When you use the default **Multi-Playlist Fleet** (via Touch Controller, Tablet Kiosk, or Parent Portal), StoryDeck Core maintains distinct Yoto Cloud playlist IDs for each book retained in your profile cache (up to your `offline_retention_limit`, default: 8 books). When you switch books, the player's internal flash storage already contains the audio for that book's playlist ID, so it plays instantly with **0 seconds Wi-Fi download**.
- When you use a single physical plastic card as a **Magic Profile Card (`primary_card_id`)**, StoryDeck rewrites that single playlist ID in place on Yoto Cloud to point to the new book. Because the physical player detects the playlist content for that `cardId` has changed, it purges its local cache for that card and must re-download the audio over Wi-Fi.
- **Best Practice:** For road trips or offline travel, keep books on distinct playlists (or dedicate individual physical MYO cards to favorite series/books). If using a single Magic Profile Card, make sure to pop the card into the player on Wi-Fi for 2–3 minutes after switching books so it finishes downloading before heading out.

#### Q: Can StoryDeck Touch hardware run without StoryDeck Core running on a server?
**A:** Yes! StoryDeck Touch firmware features **Dual-Mode Operation**:
- **Standalone Mode (Direct-to-Cloud):** If you don't run a home server or take the unit to a grandparent's home, the ESP32-S3 connects directly to Yoto Cloud APIs over Wi-Fi. It displays your official card library and controls playback with zero local server requirements.
- **StoryDeck Core Mode (Managed Homelab):** Pairing with a local Core server unlocks Audiobookshelf streaming, multi-child profiles, custom pixel art, and network proximity protections.
- You can switch between Standalone and Core modes at any time in the on-screen Grown-Ups menu (hold the gear icon for 2.5s) without reflashing.

#### Q: Can I run the Touch screen in a web browser without ESP32 hardware?
**A:** Yes! StoryDeck Core includes a built-in touch web companion at `http://<core-ip>:5055/kiosk/` that can run on any iPad, Android tablet, wall display, or desktop browser.

- **Fluid Fullscreen (Default):**
  - Navigate to `http://<core-ip>:5055/kiosk/` to automatically expand to 100% of the active display window.
- **Explicit Width × Height Dimensions:**
  - Pass custom dimensions directly in the query string:
    - `http://<core-ip>:5055/kiosk/?1024x768`
    - `http://<core-ip>:5055/kiosk/?1280x800`
    - `http://<core-ip>:5055/kiosk/?800x480`
- **Standard Resolution Presets:**
  - Use common display presets directly:
    - `?native` or `?esp32` → `800×480` (Waveshare 4.3" ESP32-S3 hardware resolution)
    - `?tablet8` → `1024×600` (7"–8" compact tablet / smart display)
    - `?tablet43` → `1024×768` (4:3 aspect ratio tablet)
    - `?tablet10` → `1280×800` (10" widescreen tablet – 16:10 standard)
    - `?720p` → `1280×720` (720p HD display – 16:9)
    - `?tablet10-hd` → `1920×1200` (10"–11" Full HD+ tablet – 16:10)
    - `?1080p` → `1920×1080` (Full HD wall dashboard / monitor – 16:9)
- **Desktop Browser Access:**
  - Navigate to `http://<core-ip>:5055/kiosk/` to access the touch interface in any desktop browser.

