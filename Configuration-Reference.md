# Configuration Reference

This guide details all configuration options, environment variables, database configuration tables, and volume mounts for **StoryDeck Core**.

---

## ⚙️ 1. Environment Variables (`.env`)

StoryDeck Core follows the twelve-factor configuration pattern. Primary variables can be passed via Docker Compose environment blocks or a `.env` file mounted to the application root.

### Server, Networking & Versioning
| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `5055` | TCP port on which the Flask HTTP daemon listens. |
| `TZ` | `UTC` | IANA timezone (e.g. `America/New_York`) used for server logs, daily rotation rollover, and Tablet Kiosk clocks (`GET /api/device/config`). |
| `LOG_LEVEL` | `INFO` | Console log verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). Use `DEBUG` for verbose route tracing and payload dumps. |
| `TRUSTED_PROXIES` | `127.0.0.1` | Comma-separated list of trusted upstream reverse-proxy IPs or CIDR blocks (e.g., `127.0.0.1,<docker-bridge-cidr>,<lan-subnet-cidr>`) used to securely resolve client IP addresses from `X-Forwarded-For` and reverse proxy SSO headers. |
| `APP_VERSION` | *(Empty)* | Optional explicit application version override injected by container CI/CD metadata (`core/version_service.py`). |

### Database & Storage Paths
| Variable | Default | Description |
| :--- | :--- | :--- |
| `DB_PATH` | `/app/data/broker.db` | Filesystem path to the primary SQLite database (`broker.db`). |
| `CACHE_DIR` | `/app/cache/thumbnails` | Local directory for storing downscaled cover art, chapter thumbnails, and cached assets. |
| `AVATARS_DIR` | `/app/data/avatars` | Persistent directory for uploaded Listener Profile avatars and generated bubble monograms. |
| `CUSTOM_ICONS_DIR` | `/app/data/custom_icons` | Persistent directory for custom/rendered 16×16 chapter icons. |
| `FIRMWARE_DIR` | `/app/data/firmware` | Persistent directory for cataloged ESP32-S3 `.bin` firmware images used by remote OTA. |
| `THUMBNAIL_SIZE` | `100` | Square pixel resolution for low-RAM microcontroller thumbnail caching (e.g. 100 for 100×100 JPEG). |

### Session Security
| Variable | Default | Description |
| :--- | :--- | :--- |
| `SECRET_KEY` | *(Local dev default if unset)* | Cryptographic secret used to sign Flask session cookies. **Always set a strong random hex string** (e.g., `openssl rand -hex 32`) in `.env` for production deployments. |

### Optional Initial Bootstrap Credentials
If provided, these environment variables seed SQLite `system_settings` on initial startup when credentials have not yet been saved via **Admin → Settings (`/admin#settings`)**:
```bash
# Audiobookshelf Connection (Required for ABS audiobooks; omit for Yoto-only mode)
ABS_BASE_URL="http://<your-server-ip>:13378"
ABS_API_KEY="your-abs-master-token"

# Yoto Developer Cloud OAuth2 (Public Client PKCE — no Client Secret used)
YOTO_CLIENT_ID="your-yoto-client-id"
YOTO_REFRESH_TOKEN="your-yoto-refresh-token"

# Optional Tinker Icons API key for 16x16 chapter icon search (Tier 2)
TINKER_API_KEY=""
```

### Optional AI Artwork Generation
| Variable | Default | Description |
| :--- | :--- | :--- |
| `AI_CHAPTER_ART_ENABLED` | `false` | Enables on-demand AI chapter artwork synthesis (`ai_service.py`). |
| `AI_PROVIDER` | `openrouter` | Provider choice: `openrouter`, `gemini`, or `claude`. |
| `OPENROUTER_API_KEY` | *None* | API key for OpenRouter chat/pixel grid models. |
| `OPENROUTER_MODEL` | `anthropic/claude-3.5-sonnet` | OpenRouter model identifier used for 16×16 pixel synthesis. |
| `GEMINI_API_KEY` | *None* | API key for Google Gemini structured JSON synthesis. |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Gemini model identifier used for chapter artwork generation. |
| `ANTHROPIC_API_KEY` | *None* | API key for Anthropic Claude models. |
| `ANTHROPIC_MODEL` | `claude-3-5-sonnet-20241022` | Anthropic Claude model identifier used for chapter artwork generation. |

---

## 🗄️ 2. SQLite Database Architecture (`broker.db`)

StoryDeck Core utilizes a modular SQLite database architecture (`broker.db` managed by the `database/` package) initialized with WAL (Write-Ahead Logging) mode to handle concurrent client requests without database locks.

### Modular Package Structure:
- `database/connection.py`: Database connection factory, pragmas, and WAL configuration.
- `database/schema.py`: 14 relational tables, indexes, and incremental `PRAGMA user_version` migrations (currently **Schema v17**).
- `database/settings.py`: System credentials, OAuth tokens, preferences, `abs_allow_user_self_service_key_gen`, `catalog_revision` (for live Touch curation reloads), and Master API Key store.
- `database/profiles.py`: Multi-user profiles, avatar metadata, auto-minted per-profile `abs_api_key`, rotation settings, and player bindings.
- `database/media.py`: Cached `media_items`, playback history (`media_playback_history`), and Yoto manual `media_series_overrides`.
- `database/curation.py`: 6-phase atomic series clustering, physical ownership flags, and deterministic rotation.
- `database/devices.py`: Hardware registration, quarantine, JWT secrets, admin PIN, and live OTA status tracking.
- `database/firmware.py`: Cataloged ESP32-S3 firmware releases (`firmware_releases`) for remote OTA deployment & rollback.
- `database/auth.py`: Multi-user 3-tier RBAC (`admin` / `member` / `guest`) authentication, Primary Super Admin protection (`is_super_admin`), immutable SSO binding (`email`, `sso_subject`), Schema v15 user Audiobookshelf account linking (`abs_api_key`, `abs_username`, `abs_user_id`), and PBKDF2-HMAC-SHA256 hashing.

### Core Schema v16 Tables (`broker.db`):
- **Users & Settings:** `admin_users` (`is_super_admin`, `email`, `sso_subject`, `abs_api_key`, `abs_username`, `abs_user_id`), `system_settings`, `shared_rules`, `shared_regex_patterns`.
- **Profiles & Curation:** `profiles` (`abs_username`, `abs_api_key`), `media_items`, `media_playback_history`, `media_series_overrides`, `profile_media_permissions`, `profile_catalog_permissions`.
- **Bridge Engine:** `bridge_slots` (`profile_primary`, `permanent_myo`, `profile_cache`, `ephemeral_offline`, Schema v14 permanent `nickname`, and Schema v16 `offline_mode`, `offline_hours`, `offline_meta`, `local_progress`), `bridge_tracks` (`abs_item_id`, `book_title`, `book_duration` for multi-book series cards).
- **Hardware & OTA:** `esp32_devices`, `firmware_releases`.

---

## 📦 3. Persistent Volumes

When running inside Docker, preserve the following directory paths on the host:

```yaml
volumes:
  - ./data:/app/data       # broker.db, state, and uploaded firmware binaries
  - ./cache:/app/cache     # Downscaled thumbnail and chapter artwork cache
```

> [!TIP]
> Ensure the host directory permissions allow read/write access to user `1000:1000` or the user specified in your container environment.

