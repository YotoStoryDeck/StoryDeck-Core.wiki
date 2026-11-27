# Audiobookshelf Configuration Guide

This guide explains how to connect your self-hosted **[Audiobookshelf (ABS)](https://www.audiobookshelf.org/)** server to **StoryDeck Core** so admins can scope audiobooks per Listener Profile, stream MP3s to physical Yoto players, and synchronize listening progress bi-directionally.

---

## 🔑 1. Master Connection, Admin Permission Check & `root` vs `admin` Hierarchy (`ABS_BASE_URL` / `ABS_API_KEY`)

StoryDeck Core uses an Audiobookshelf administrator/service API credential to index libraries, cache cover art, generate chapter tracklists, stream audio files, and **automatically mint scoped `"Act on behalf of user"` API keys (`POST /api/api-keys`)** for both Profiles and household User accounts.

### Generating the Master API Key in Audiobookshelf
1. Sign in to Audiobookshelf as a **Root** or **Admin** user.
2. Go to **Settings → API Keys** (ABS `v2.26+`, where legacy personal API tokens are being phased out in favor of Admin-managed API keys).
3. Click **Add API Key**, name it (e.g., `StoryDeck Core Master`), affiliate it with a **`root`** (recommended) or **`admin`** user, and copy the generated JWT key.
4. Enter your **ABS Server URL** (`http://<abs-server-ip>:13378` or internal Docker URL) and **Master API Key** under **Admin Console (`/admin#settings`) → Audiobookshelf** and click **💾 Save ABS Settings** (or bootstrap via `.env`).

### Live Master Key Permission Check (`GET /api/admin/abs/permission-status`)
When you load or save **Admin → Settings → Audiobookshelf**, StoryDeck Core verifies the Master API key against `GET /api/me` (`ABSClient.check_master_key_permissions()`) and displays a live permission banner (`#absAdminPermissionNotice`):
- **✅ Root Master Key (`type: "root"` — Recommended):** Can automatically match and mint scoped `"Act on behalf of user"` API keys (`POST /api/api-keys`) for **all** Audiobookshelf accounts (`user`, `admin`, and `root`).
- **✅ Standard Admin Master Key (`type: "admin"`):** Can automatically match and mint scoped API keys for **`user`** and **`admin`** Audiobookshelf accounts, **but cannot auto-generate keys for `root` Audiobookshelf accounts** (Audiobookshelf returns `HTTP 403 Forbidden` and omits `root` tokens from `GET /api/users` to prevent privilege escalation). If a user attempts to auto-match a `root` ABS account while Core uses a standard `admin` Master key, StoryDeck preserves any existing key and surfaces an explicit root-vs-admin explanation.
- **⚠️ Non-Admin Master Key (`type: "user"`):** Displays an amber warning banner alerting you that StoryDeck cannot call `/api/users` or `POST /api/api-keys`, meaning an ABS Administrator will need to manually generate `"Act on behalf of"` API keys for profiles and users for personalized listening settings.

### Self-Service User Key Generation Policy Toggle
Under **Admin → Settings → Audiobookshelf**, administrators can toggle **`Allow users to self-link & auto-generate ABS API keys`** (`abs_allow_user_self_service_key_gen`, enabled by default):
- **Enabled (Default):** Signed-in household users (`admin`, `member`, and registered `guest` accounts) can auto-match, recreate, or unlink their personal ABS API key from **✏️ Profile** in the sidebar.
- **Disabled:** Non-admin users cannot generate or modify ABS API keys via self-service (`HTTP 403`) and see an notice instructing them to contact an Administrator (`Admin → Users & Access`).

---

## 👨‍👩‍👧 2. Profile Scoping & Automated Profile API Key Minting

StoryDeck Core isolates what each profile sees and keeps every profile's Audiobookshelf progress separate:

### Option A: 1-Click Auto-Discovery (`⚡ Auto-Discover Household Profiles`)
Open **Admin → Profiles** and click **Auto-Discover Household Profiles** (`/api/admin/discovery/household-match`):
- StoryDeck Core queries your Yoto players and Audiobookshelf users simultaneously, fuzzy-matching profile names (e.g., player *"Alex's Mini"* ↔ ABS user `alex`) for 1-click profile provisioning.

### Option B: Profile Mapping & Automatic Scoped Key Provisioning (`/admin#profiles`)
When creating or updating a Profile (`PUT /api/admin/profiles/<profile_id>`):
1. **Audiobookshelf Username (`abs_username`) & Automatic Key Minting:**
   - Selecting an `abs_username` automatically calls `ABSClient.provision_profile_api_key(profile_id, abs_username)` to mint a dedicated **`StoryDeck Profile [<profile_id>] (<abs_username>)`** API key in Audiobookshelf (`POST /api/api-keys`) and stores it in `profiles.abs_api_key`.
   - Changing or clearing a profile's `abs_username` (or deleting the profile) automatically revokes the old `StoryDeck Profile [<profile_id>]` API key on Audiobookshelf (`ABSClient.revoke_profile_api_key()`).
2. **Custom Profile API Key Override (Optional):** You can also paste an explicit per-profile `abs_api_key` or override `abs_library_id` if desired.
3. **Tag Filtering (`abs_tag` & `abs_default_children_tags`):**
   - Configure default household profile tags (e.g., `Listener`, configurable in **Settings → Audiobookshelf Tags** or via **One-Stop Matrix Tagging** `POST /api/admin/abs/item-tags`).
   - Optionally restrict a profile further with a personal `abs_tag` (e.g., `alex-reads`).

---

## 🎧 3. Household User ABS Account Linking, Lifecycle & Target Player Override (Schema v15)

In addition to listener/listener Profiles, **adult and registered household user accounts (`admin_users`)** can link their own personal Audiobookshelf account so admins can play their own audiobooks on any Yoto player in the house while keeping their personal listening progress separate from Listener Profiles:

### 3-Step User ABS Linking & Key Lifecycle
1. **Auto-Link or Manual Link (`POST /api/auth/abs/auto-match` / `POST /api/auth/abs/verify`):**
   - Just like Authentik SSO, clicking **🔗 Auto-Match ABS** in **✏️ Profile** (or inside **Admin → Users & Access → Edit User**) matches the user against Audiobookshelf `GET /api/users` by **case-insensitive Email first**, then **case-insensitive Username second** (`ABSClient.match_abs_user()`).
   - Once matched, Core automatically calls `POST /api/api-keys` to mint a scoped **`StoryDeck Core (<abs_username>)`** API key (`Act on behalf of user`) and saves `abs_api_key`, `abs_username`, and `abs_user_id` on `admin_users` (never exposing raw `abs_api_key` in browser JSON responses; only `has_abs_api_key: true`).
   - Users or Admins can also expand **Advanced: Paste Custom ABS API Key** to verify (`GET /api/me`) and bind a manually generated key.
2. **Once Linked — Unlink or Force Recreate Key:**
   - When linked, the modal displays **`Linked: <abs_username>`** and switches the primary action button to **`🔄 Recreate Key`** alongside **`Unlink`**.
3. **Guaranteed Old-Key Deletion on Both Unlink and Force Recreate:**
   - Clicking **`Unlink`** (`POST /api/auth/abs/unlink`) or **`🔄 Recreate Key`** (`POST /api/auth/abs/auto-match`) extracts the exact `keyId` UUID directly from the stored ABS API key's JWT payload (`ABSClient.extract_api_key_id_from_jwt()`) and issues `DELETE /api/api-keys/<keyId>` on Audiobookshelf (plus a sweep of `GET /api/api-keys` for any matching `StoryDeck Core (<username>)` key), while never deleting Core's own Master API key.
   - During **`🔄 Recreate Key`**, the new key is minted **first** and the old key is deleted immediately **after** the new key is confirmed, so a failed call (such as `403 Forbidden` on a `root` user with a standard `admin` master key) never destroys an existing working key.
4. **Registered Guests vs. Unregistered LAN Guests (`user_<uid>` vs. `guest_stream`):**
   - **Signed-in users (`admin`, `member`, and registered `guest` accounts with `is_lan_guest == false`)** automatically receive their own dedicated **Personal User Card** (`slot_id = "user_<user_id>"`, `kind = "user_primary"`, nicknamed `<Name>'s Card`) when playing via their personal ABS account (`use_user_abs`) or from the `All Books` view—preserving their physical `yoto_card_id` in place and caching offline track SHAs in `cache_user_<uid>_<book>` without touching any listener's Profile Card.
   - **Unregistered Trusted LAN Guest guests (`is_lan_guest == true`)** never create a user account or a persistent card in the Cards inventory; their playback uses a single ephemeral `guest_stream` streaming playlist slot authenticated with StoryDeck Core's Master ABS API key.
   - **Automatic Master-Key Fallback (`_invalid_user_tokens`):** If a user's scoped `abs_api_key` is absent, expired, or restricted (such as a `root` ABS account when Core's Master key is a standard `admin`), `ABSClient.get_item()` and `ABSClient.get_media_progress()` automatically fall back to the Master ABS API key (`/api/items/<id>?expanded=1` and `/api/users/<abs_user_id>`) and cache the rejected token in `_invalid_user_tokens` so playback and chapter progress suggestions continue seamlessly without repeated `401` warnings.

---

## 🔄 4. Bi-Directional Listening Progress Synchronization

- **ABS → StoryDeck Core (Recent Shelf & Rotation):** During catalog pulls and scheduled refreshes (`core/scheduler.py`), StoryDeck Core queries each profile's `abs_username` progress (`/api/users/<uid>` -> `mediaProgress.lastUpdate`) and merges it into SQLite `media_playback_history`—keeping the Touch/Kiosk **Recently Played** tier and Web Portal **Continue Listening** shelf in sync with mobile ABS listening.
- **StoryDeck Core → ABS (Live Streaming Progress):** As physical Yoto players stream chapters over `/s/audio/<slot_id>/<track_idx>`, `PlaybackManager` (`core/bridge/playback.py`) resolves the slot's `owner_profile_id` (supporting both `profile_id` and `user:<user_id>` for personal adult ABS playback), computes elapsed book time from byte ranges, and syncs `currentTime` and `timeListened` back to that profile's or user's Audiobookshelf account (unless **Own Place** is enabled on the card slot).

---

## 📚 5. Metadata & Series Best Practices

- **Authoritative Series Split:** Audiobookshelf serves as the **single source of truth** for audiobook series (`series` and `sequence` fields). Core rejects manual series edits targeting ABS items (`400 Bad Request`) so rescans never conflict with ABS metadata; use Core's **Series Override** modal exclusively for unsequenced Yoto cards (`type IN ('yoto', 'yoto_myo')`).
- **Embedded Chapter Markers:** M4B files with clean ID3/MP4 chapters translate directly into navigable tracks on Touch, Web Portal, and physical Yoto players.
- **High-Contrast Covers:** Clear artwork in Audiobookshelf produces crisp 160×254 Touch covers and 16×16 Yoto LED pixel icons.
