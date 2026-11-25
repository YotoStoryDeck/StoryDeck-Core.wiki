# Installation and Setup

This guide provides instructions for deploying **StoryDeck Core** in production using Docker Compose or for local development using a Python virtual environment.

---

## 📋 Prerequisites

Before deploying StoryDeck Core, ensure you have:
- Docker and Docker Compose installed (recommended for production).
- Python 3.10+ (3.12 recommended if deploying directly or developing locally).
- **Yoto Developer App:** A free Public Client application registered on [dashboard.yoto.dev](https://dashboard.yoto.dev) (see [Yoto Developer App & OAuth Setup](Yoto-Developer-App-&-OAuth-Setup)). StoryDeck Core handles Yoto OAuth2 PKCE, player control, MQTT telemetry, MP3 streaming, and offline uploads natively in one container.
- **Audiobookshelf (Optional, for Local Audiobooks & Podcasts):** A self-hosted [Audiobookshelf](https://www.audiobookshelf.org/) instance (`ABS_BASE_URL` + `ABS_API_KEY`; see [Audiobookshelf Configuration](Audiobookshelf-Configuration)). Omit `ABS_*` to run Core purely for Yoto Club, retail, and MYO cards.

> [!NOTE]
> **Single-Container Deployment:**  
> All streaming, `ffmpeg` transcoding, offline Yoto uploads, and MQTT telemetry run natively inside StoryDeck Core — no separate bridge container is required. Configure Audiobookshelf and Yoto PKCE directly in `/admin#settings` after first launch.

---

## 🐳 Docker Compose Deployment (Production)

Running StoryDeck Core in Docker Compose ensures persistent storage, automatic container restarts, and consistent environment configurations.

### 1. Create Deployment Directory and `docker-compose.yml`

Create an application directory and save the following `docker-compose.yml`:

```yaml
services:
  storydeck-core:
    image: ghcr.io/yotostorydeck/storydeck-core:latest
    container_name: storydeck-core
    restart: unless-stopped
    ports:
      - "${PORT:-5055}:5055"
    env_file:
      - .env
    volumes:
      - ./data:/app/data
      - ./cache:/app/cache
```

### 2. Configure Environment Variables (`.env`)

Create a `.env` file in the same directory alongside `docker-compose.yml`. Docker Compose will automatically read these variables into the container via `env_file`:

```env
# ==============================================================================
# Server & Session Security
# ==============================================================================
PORT=5055
LOG_LEVEL=INFO
SECRET_KEY=change_this_to_a_random_secure_hex_key

# Optional: Reverse-Proxy IP allowlist for X-Forwarded-For resolution and SSO headers (e.g. Authentik, NPM, Cloudflare Access)
TRUSTED_PROXIES=127.0.0.1,<docker-bridge-cidr>,<lan-subnet-cidr>

# ==============================================================================
# Storage Paths (inside container)
# ==============================================================================
DB_PATH=/app/data/broker.db
CACHE_DIR=/app/cache/thumbnails
AVATARS_DIR=/app/data/avatars
CUSTOM_ICONS_DIR=/app/data/custom_icons
FIRMWARE_DIR=/app/data/firmware
THUMBNAIL_SIZE=100

# ==============================================================================
# Optional: Audiobookshelf (Can also be configured in Web Admin at /admin#settings)
# ==============================================================================
# ABS_BASE_URL=http://<your-abs-server>:13378
# ABS_API_KEY=your_abs_api_key_here

# ==============================================================================
# Optional: Yoto Cloud Public Client / PKCE (Can also be linked in /admin#settings)
# ==============================================================================
# YOTO_CLIENT_ID=your_yoto_developer_client_id
# YOTO_REFRESH_TOKEN=your_yoto_oauth_refresh_token

# ==============================================================================
# Optional: Tinker Icons & AI Chapter Artwork Generation
# ==============================================================================
# TINKER_API_KEY=
AI_CHAPTER_ART_ENABLED=false
# AI_PROVIDER=openrouter  # openrouter | gemini | claude
# OPENROUTER_API_KEY=
# OPENROUTER_MODEL=anthropic/claude-3.5-sonnet
# GEMINI_API_KEY=
# GEMINI_MODEL=gemini-2.5-flash
# ANTHROPIC_API_KEY=
# ANTHROPIC_MODEL=claude-3-5-sonnet-20241022
```

### 3. Launch the Stack

Start StoryDeck Core in detached mode:

```bash
docker compose up -d
```

Check the startup logs:

```bash
docker compose logs -f
```

The Core server will be accessible at:
- Mobile Parent Portal: `http://<server-ip>:5055/`
- Web Admin Portal: `http://<server-ip>:5055/admin`
- Tablet Kiosk: `http://<server-ip>:5055/kiosk/`
- Health Probe: `http://<server-ip>:5055/health`

---

## 🐍 Bare-Metal / Local Development Setup

For local hacking and testing on Windows, macOS, or Linux:

### 1. Clone Repository and Create Virtualenv

```bash
git clone https://github.com/YotoStoryDeck/StoryDeck-Core.git
cd StoryDeck-Core
python -m venv venv

# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# Linux / macOS:
# source venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure Environment

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Edit `.env` to set a random hex `SECRET_KEY`, and optionally supply `ABS_BASE_URL` and `ABS_API_KEY` if connecting to an Audiobookshelf server. All service credentials and initial administrator onboarding are completed interactively via `/admin/setup` and `/admin#settings` once running.

### 3. Start the Flask Server

```bash
python app.py
```

The server binds to `0.0.0.0:5055`.
