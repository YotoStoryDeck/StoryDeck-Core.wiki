# StoryDeck Core REST API Specification

This document provides a comprehensive reference for the HTTP REST API routes (across 15 modular Flask Blueprints under `routes/`) exposed by **StoryDeck Core** (listening on TCP port `5055`).

---

## 🔒 Authentication & Headers

StoryDeck Core utilizes a layered Role-Based Access Control (RBAC) and device authentication model:

1. **Master API Key (`master_api_key` — Role: `admin`):**
   - Authorizes external automation clients, scripts, and CLI tools.
   - Accepted formats: `X-Api-Key: <key>`, `Authorization: Bearer <key>`, or `?apikey=<key>` (`GET`).
2. **ESP32 / Kiosk Rotating JWT (`get_current_device()`):**
   - Paired hardware appliances authenticate with `Authorization: Bearer <device_jwt>` (24h access + 30d refresh tokens with instant `token_version` revocation).
3. **Web Session Cookies (`admin` vs `member` & Trusted LAN Guest):**
   - `@require_admin` (`admin` role required; never permits LAN guest bypass) protects `/admin` and `/api/admin/*`.
   - `@require_auth` (`admin`, `member`, or private RFC1918 LAN guest when `lan_sitter_access_enabled` is true) protects `/` Web Portal endpoints.
4. **Reverse-Proxy SSO (`TRUSTED_PROXIES`):**
   - Honors `X-authentik-username`, `X-Forwarded-User`, `Remote-User`, and `Cf-Access-Authenticated-User-Email` exclusively from configured proxy CIDRs.

---

## 📑 Complete Endpoint Catalog

| Domain / Category | Method | Route Path | Auth Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Microcontroller Client** | `GET` | `/health` | Public | Core health check and active feature flags (`abs_enabled`, `yoto_enabled`, `ai_chapter_art`). |
| | `GET` | `/api/profiles` | Public / Device | Lists Listener Profiles with avatars, monograms, and assigned player IDs. |
| | `GET` | `/api/kids/<child_name>/abs` | Device JWT / Admin | Scoped Audiobookshelf catalog with series clustering, `series_cover`, and 6-phase rotation (also accepts `__all__` for Standalone Player mode). |
| | `GET` | `/api/kids/<child_name>/yoto` | Device JWT / Admin | Curated Yoto Cloud cards & MYO playlists including manual `media_series_overrides` (also accepts `__all__` for Standalone Player mode). |
| | `GET` | `/api/kids/<child_name>/catalog` | Device JWT / Admin | Additive single-request Tablet Kiosk endpoint returning combined `{"abs": [...], "yoto": [...]}` (`__all__` scopes to household + `device_id` playback history; ESP32 Touch continues using `/abs` & `/yoto`). |
| | `GET` | `/api/media/<media_id>/tracks` | Device JWT / Admin | Sanitized chapter/track breakdown and 16×16 pixel icon URLs for displays. |
| | `POST` | `/api/devices/register`, `/api/device/register` | Public / Device | Device self-announcement, quarantine gate (`202`), token pair issue (`200`), and `boot_state` (`verified` / `rolled_back`) reporting. |
| | `POST` | `/api/device/auth/refresh` | Refresh Token | Exchanges a valid 30-day refresh token for a fresh 24-hour device JWT. |
| | `GET` | `/api/device/config` | Public / Device | Returns assigned default profile, admin PIN, player lock, exclusion flags, and `ota` status block. |
| | `PUT,POST` | `/api/device/settings` | Public / Device | Bi-directional persistence of Settings PIN, player lock, profile assignment, and JSON settings. |
| | `POST` | `/api/play` | Device JWT / Admin | Dispatches playback of an ABS audiobook or Yoto card to the resolved physical Yoto player and records both profile and `device:<id>` history in `media_playback_history`. |
| | `POST` | `/api/player/control` | Device JWT / Admin | Remote transport commands (`play`, `pause`, `stop`, `next`, `prev`, `back30`, `fwd30`, `seek`, `volume`, `sleep_timer`, `speed`), forwarding optional `minutes`, `position`, and `speed` to `dispatch_player_control()`. |
| **Media & Web Portal** | `GET` | `/` | `@require_auth` | Serves the 4-Tab Mobile Web Portal (`templates/portal.html`). |
| | `GET` | `/api/thumb`, `/api/cover/<item_id>` | Public | Cached thumbnail, direct book cover (`/api/cover/<item_id>`), & custom chapter icon proxy (`type=abs`, `yoto`, `abs_chapter`). |
| | `GET` | `/favicon.ico` | Public | Site favicon. |
| **Web Admin, Auth & Users** | `GET` | `/login`, `/admin`, `/admin/setup`, `/admin/login` | Public / SPA | Serves the primary household login view (`/login`), Web Admin SPA dashboard, and onboarding/alias login routes. |
| | `GET` | `/api/admin/auth/status` | Public | Reports `setup_required`, admin & `portal_authenticated` status, active identity, and public `sso` configuration metadata. |
| | `POST` | `/api/admin/auth/setup`, `login`, `logout` | Public / Session | Initial onboarding admin creation, session login, and logout (returns OIDC/SSO logout redirect URL with `post_logout_redirect_uri` & `id_token_hint` when configured). |
| | `GET` | `/api/auth/sso/config`, `/api/auth/sso/login` | Public | Returns public SSO button metadata and dispatches unified ForwardAuth or OIDC sign-in redirects with role-aware return routing. |
| | `GET` | `/api/auth/oidc/login`, `/api/auth/oidc/callback` | Public | Initiates Authorization Code + PKCE (`S256`) OIDC login (`openid email profile groups`) and handles provider callback exchange/session creation. |
| | `GET,PUT` | `/api/auth/me` | Public / `@require_auth` | Returns active user identity/role (`admin`, `member`, `guest`, or `is_lan_guest`) or performs self-service profile & ABS account updates. |
| | `POST` | `/api/auth/abs/auto-match`, `unlink`, `verify` | `@require_auth` | Matches user against ABS by `email` → `username` and auto-mints a scoped API key (`POST /api/api-keys`), immediately unlinks & deletes the old key on ABS, or verifies a custom ABS API key (`GET /api/me`). |
| | `GET,POST` | `/api/admin/users` | `@require_admin` | Lists or creates household user accounts (`admin`, `member`, `guest`, or `super_admin` roles) with optional SSO or ABS auto-matching. |
| | `PUT,DELETE` | `/api/admin/users/<user_id>` | `@require_admin` | Updates role/password/display name/ABS link or deletes a user (enforces Primary Super Admin & last-admin protection). |
| **Profiles Management** | `GET` | `/api/admin/profiles` | `@require_admin` | Returns all household Listener Profile definitions and configurations. |
| | `PUT,DELETE` | `/api/admin/profiles/<profile_id>` | `@require_admin` | Creates, updates, or deletes a Listener Profile (limits, rollover hour, playback mode, primary card). |
| | `POST` | `/api/admin/profiles/<profile_id>/avatar` | `@require_admin` | Uploads a custom portrait avatar resized for Touch & Admin displays. |
| | `GET` | `/api/avatar/<profile_id>` | Public | Serves custom avatar portrait or generated colored monogram. |
| **Catalog, Series & Art Studio** | `GET` | `/api/admin/catalog/matrix` | `@require_admin` | Complete unified catalog matrix with manual series overrides & per-profile states. |
| | `POST` | `/api/admin/catalog/highlight/<media_id>` | `@require_admin` | Toggles seasonal/pinned highlight status (`is_highlight`) for a media item. |
| | `POST` | `/api/admin/catalog/physical/<media_id>` | `@require_admin` | Toggles physical card ownership (`has_physical`) for a media item. |
| | `POST` | `/api/admin/catalog/refresh`, `/refresh/<profile_id>` | `@require_admin` | Forces immediate catalog cache regeneration and rotation re-roll globally or per profile. |
| | `POST` | `/api/admin/catalog/sync` | `@require_admin` | Synchronizes audiobooks, Yoto cards, groups, and playback history from upstream servers. |
| | `POST` | `/api/admin/curation/shared-rule` | `@require_admin` | Updates baseline household rules (`include_all`, `include_myo_by_default`). |
| | `POST` | `/api/admin/curation/permission` | `@require_admin` | Sets explicit single-card profile access (`allow`, `exclude`, `reset`). |
| | `POST` | `/api/admin/curation/batch-permissions` | `@require_admin` | Bulk-updates permissions and optional highlights across selected items. |
| | `POST` | `/api/admin/curation/batch-highlight` | `@require_admin` | Batch-toggles seasonal highlight status across selected items. |
| | `POST` | `/api/admin/curation/batch-physical` | `@require_admin` | Batch-toggles physical card ownership across selected items. |
| | `POST` | `/api/admin/abs/item-tags` | `@require_admin` | Updates tags on Audiobookshelf items via ABS REST API. |
| | `GET,PUT` | `/api/admin/yoto/cards` | `@require_admin` | Lists commercial/MYO Yoto cards or updates card metadata. |
| | `GET,PUT` | `/api/admin/media/<media_id>/tracks` | `@require_admin` | Inspects or edits track/chapter metadata and icons. |
| | `GET` | `/api/admin/icons/search` | `@require_admin` | Multi-tier icon search (Existing Library → YotoIcons → Tinker → AI synthesis). |
| | `POST` | `/api/admin/media/<media_id>/auto-match-icons` | `@require_admin` | Automatically matches track titles to 16×16 community pixel icons. |
| | `POST` | `/api/admin/media/<media_id>/tracks/<idx>/icon`, `batch-icon` | `@require_admin` | Assigns custom/corner-numbered 16×16 artwork to one or multiple tracks. |
| | `POST` | `/api/admin/media/<media_id>/sync-bridge-icons` | `@require_admin` | Pushes local custom item icons to Core's embedded bridge icon cache. |
| | `POST,DELETE` | `/api/admin/media/<media_id>/series` | `@require_admin` | Assigns/clears manual Yoto series override in `media_series_overrides` or reverts to upstream auto-detection. |
| | `POST` | `/api/admin/media/batch-series` | `@require_admin` | Atomically assigns shared `series` and sequenced numbers across selected Yoto cards. |
| **Hardware, Discovery & OTA** | `GET` | `/api/admin/devices` | `@require_admin` | Lists all ESP32 Touch & Web Kiosk devices, approvals, IPs, and OTA status. |
| | `PUT,DELETE` | `/api/admin/devices/<mac_address>` | `@require_admin` | Updates device approval/profile/player lock/PIN or deletes device registration. |
| | `GET` | `/api/admin/devices/<mac_address>/ping` | `@require_admin` | Probes live Touch `/heap` reachability over LAN and refreshes `last_seen`. |
| | `POST` | `/api/admin/devices/<mac_address>/revoke` | `@require_admin` | Increments `token_version` and quarantines device immediately. |
| | `POST` | `/api/admin/devices/<mac_address>/reset-pin` | `@require_admin` | Resets a device's 4-digit Settings Menu PIN. |
| | `POST` | `/api/admin/devices/prune` | `@require_admin` | Removes stale unapproved devices inactive beyond `hours` (default `48`). |
| | `GET` | `/api/admin/discovery/players`, `abs-users`, `household-match` | `@require_admin` | Discovers Yoto players, ABS users, and computes fuzzy profile matches. |
| | `POST` | `/api/admin/discovery/auto-import` | `@require_admin` | Provisions matched Listener Profiles in SQLite. |
| | `GET` | `/api/admin/firmware` | `@require_admin` | Lists cataloged ESP32-S3 firmware releases (`file_exists`, SHA-256, notes). |
| | `GET,POST,PUT` | `/api/admin/firmware/upstream`, `upstream/download`, `upstream/settings` | `@require_admin` | Checks `YotoStoryDeck/StoryDeck-Touch` GitHub releases, toggles pre-release tracking, and downloads upstream `.bin` assets into Core. |
| | `POST` | `/api/admin/firmware/upload` | `@require_admin` | Uploads and validates `0xE9` ESP32-S3 `.bin` image into `FIRMWARE_DIR` & `firmware_releases`. |
| | `POST,DELETE` | `/api/admin/firmware/<version>/set-latest`, `/<version>` | `@require_admin` | Promotes release as active latest or deletes DB record & binary image. |
| | `POST` | `/api/admin/devices/<mac_address>/update`, `update-all` | `@require_admin` | Dispatches single, rollback, or rolling LAN OTA triggers (`POST http://<ip>/ota/trigger`). |
| | `GET` | `/api/firmware/<version>/firmware.bin` | LAN / JWT / Admin | Streams firmware `.bin` with `X-SHA256`, `X-Firmware-Version`, and `Content-Length`. |
| | `POST` | `/api/devices/<mac_address>/ota-progress` | LAN / JWT / Admin | Records live chunked flashing status and `0–100%` progress from ESP32 units. |
| | `GET,POST,DELETE` | `/api/admin/devices/<mac_address>/cache/*` | `@require_admin` | Relays MicroSD `status`, `prune`, `refresh`, and full cache `purge` (`/sd/cache`) to Touch hardware (aliases on `/api/devices/<mac>/cache/*`). |
| **Settings, Diagnostics & OAuth** | `GET,PUT` | `/api/admin/settings/credentials`, `abs-tags`, `catalog` | `@require_admin` | Reads/updates upstream credentials, default ABS profile tags, rotation, `offline_series_packing` (`chapters` / `condense`), `abs_allow_user_self_service_key_gen`, & `lan_sitter_access_enabled` settings. |
| | `GET,PUT` | `/api/admin/abs/permission-status` | `@require_admin` | Checks whether the Master ABS API key belongs to a `root` or `admin` ABS account (`check_master_key_permissions`) and toggles `allow_user_self_service_key_gen`. |
| | `GET,POST` | `/api/admin/security/api-key`, `regenerate-api-key` | `@require_admin` | Views or regenerates 32-char hex `master_api_key`. |
| | `GET` | `/api/admin/abs/server-tags`, `/api/admin/version` | `@require_admin` | Fetches live ABS tags or Core version & GitHub update availability. |
| | `POST` | `/api/admin/test/abs`, `yoto`, `bridge`, `tinker`, `ai` | `@require_admin` | Executes live connectivity and API validation checks. |
| | `POST` | `/api/admin/cache/purge` | `@require_admin` | Clears Core's local cover thumbnail disk cache. |
| | `POST,GET` | `/api/admin/yoto/oauth/start`, `finish`, `/s/yoto-callback` | `@require_admin` / Public | Browser PKCE Yoto Cloud authorization handshake and callback landing. |
| **Embedded Bridge & Web Portal** | `GET,HEAD` | `/s/health`, `/s/stream/<slot>`, `/s/audio/<slot>/<idx>` | Public | Bridge health probe and `ffmpeg` HTTP `206` MP3 audio streams with tap-time ABS resume, pause-without-Range resume, 5s `WarmBuffer` warm start, and 2.5s silent MP3 + MQTT chapter auto-jump. |
| | `GET` | `/s/icon/<slot>.png`, `/s/icon/<slot>/<idx>.png` | Public | 16×16 Yoto player LED icons with procedural chapter number / progress / pixel-art style rendering (`?style=cover-tr|cover-big|number|progress|random`). |
| | `GET,POST,PUT,DELETE` | `/api/cards`, `/api/cards/<slot_id>` | `@require_member` | Manage profile primary & Fleet MYO slots, permanent card `nickname`, per-card `series_packing`, and live or persisted offline `transcode` state/error details. |
| | `GET,POST` | `/api/cards/detect`, `/api/cards/pair` | `@require_member` | Live MQTT physical MYO card detector (Editable MYO / blank `hMkni` vs Locked Retail) and physical card pairing / re-pairing handler. |
| | `POST` | `/api/cards/<slot_id>/speed`, `own-place`, `mode`, `transfer`, `retry`, `pin`, `/assign` | `@require_member` / `@require_auth` | Updates playback speed, `own_place`, delivery mode (`streaming`, `offline_next`, `offline_book`, `offline_series` — auto-superseding stale offline jobs), offline transfer controls (`pause`, `stop`, `start`/`resume`, `cancel`) & `retry`, pin lock, and ABS/Yoto assignments (with `series_start`: `selected`/`active`/`beginning`). |
| | `GET,POST` | `/api/bridge/chapters/lookup/<item_id>`, `/apply/<item_id>` | `@require_member` | Audible/Audnexus chapter marker lookup (with automatic intro/outro branding strip) and 1-click chapter repair on Audiobookshelf items. |
| | `GET,POST` | `/api/bridge/transfer/analyse/<card_id>`, `/apply/<card_id>` | `@require_member` | Old MYO Card-to-ABS Viterbi track-duration matcher and live MQTT listening position transfer to Audiobookshelf. |
| | `GET,DELETE,POST` | `/api/yoto/playlists*`, `/api/yoto/auth-status` | `@require_auth` | Inspects/pins/deletes/prunes Yoto Cloud playlists and monitors live OAuth token health. |
| | `GET,POST` | `/api/player/devices`, `status/<id>`, `transport`, `play`, `/api/bridge/mqtt/status` | `@require_auth` | Household Yoto player telemetry, Web Portal transport controls (seek, ±30s, sleep timer, speed, volume clamp), explicit chapter `mark_exact_next`, and embedded MQTT bridge status. |
| | `GET` | `/api/library/profile/<id>`, `recent/<id>`, `yoto`, `book/<id>/details` | `@require_auth` | Unified ABS + Yoto (`yoto` & `yoto_myo`) portal catalog (`__all__` unrestricted; emits `X-Exclude-Single-Card-Series` header), Continue Listening shelf, household Yoto cards, and book chapter details with user/profile ABS progress lookup (`suggested_chapter`, `current_time`, `has_progress`, `progress_owner`). |
