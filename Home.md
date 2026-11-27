<p align="center">
  <img src="images/storydeck-icon.svg" alt="StoryDeck Logo" width="96" height="96">
</p>

# Welcome to StoryDeck Core

**StoryDeck Core** is the central orchestration server for the StoryDeck child-safe smart audio ecosystem. It acts as a lightweight, secure home gateway that unifies audio catalogs from [Audiobookshelf](https://www.audiobookshelf.org/) and [Yoto](https://my.yotoplay.com/), presents a child-friendly visual catalog, protects content with granular profile rules and grown-ups PIN gates, and proxies control commands to physical hardware and player clients.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    subgraph Clients["StoryDeck Clients"]
        TouchESP32["StoryDeck Touch<br/>(ESP32-S3 Physical Display)"]
        TouchWeb["StoryDeck Tablet Kiosk<br/>(/kiosk/)"]
        ParentPortal["Mobile Parent Portal<br/>(/)"]
        WebAdmin["Browser<br/>(Admin Portal /admin)"]
    end

    subgraph Core["StoryDeck Core (Port 5055)"]
        FlaskAPI["Flask API & Routing Engine"]
        DB[("Modular SQLite Database<br/>broker.db (Schema v16)")]
        Auth["RBAC, LAN Sitter & Device JWTs<br/>Session Manager"]
        PlayerSvc["Unified Player Service &<br/>Embedded Bridge / MQTT Engine"]
        Proxy["Media, Artwork & Firmware Repo<br/>Caching & OTA Server"]
        Presence["Subnet Presence &<br/>Travel Proximity Detector"]
    end

    subgraph Upstream["Upstream Providers"]
        ABS["Audiobookshelf Server<br/>(Optional Local Audiobooks & Podcasts)"]
        YotoCloud["Yoto Official Cloud API<br/>(OAuth2 PKCE, AWS IoT MQTT & MYO Cards)"]
    end

    TouchESP32 -->|"REST / /api/*"| FlaskAPI
    TouchWeb -->|"REST / /kiosk/ & /api/*"| FlaskAPI
    ParentPortal -->|"REST / /api/cards, /player, /library"| FlaskAPI
    WebAdmin -->|"HTML/JS / /admin"| FlaskAPI

    FlaskAPI <--> DB
    FlaskAPI <--> Auth
    FlaskAPI <--> Presence
    FlaskAPI <--> PlayerSvc

    PlayerSvc -->|"Stream & Sync Progress"| ABS
    PlayerSvc -->|"OAuth2 PKCE, REST, MQTT & Offline Uploads"| YotoCloud
```

---

## 🚀 Key Capabilities

- **Parent-First 4-Tab Mobile Portal (`/`):** Remote control household Yoto players (transport, scrub seek, `-30s`/`+30s`, speed, sleep timers, Continue Listening shelf), browse unified **Audiobookshelf + Yoto (Retail & MYO)** profile catalogs matching the Tablet Kiosk with source filters and chapter pickers, manage primary & Fleet MYO cards (`⚡ Stream`, `⏱️ 5h Offline Window`, `💾 Whole Book Offline`, `📚 Series Offline`), and curate Yoto Cloud playlists — with automatic lockout banner if the Yoto API token requires re-auth.
- **Consolidated Bridge Engine (`core/bridge/`):** Built-in `ffmpeg` HTTP `206` MP3 streamer with 5s `WarmBuffer` warm starts, silence-snapped (`silencedetect`) chapter cuts, 99-track sliding window (`window_start`), tap-time ABS resume with pause-without-`Range` handling and 2.5s silent MP3 + MQTT chapter auto-jump, multi-book series chaining, 3 offline copy modes (`next` 5-hour rolling window, `book`, and `series`) with live 5-track hybrid mixed playlists (`save_mixed_playlist`), `own_place` local SQLite progress isolation, Yoto CDN cover & procedural 16×16 chapter icon uploads, Audible/Audnexus Chapter Finder, and Old MYO Card-to-ABS Viterbi Position Transfer (single-container architecture — zero external bridge container required).
- **Yoto Card Series & Sequence Overrides:** Manually group unsequenced commercial Yoto and MYO cards into curated series via autocomplete modals and drag-and-drop sequence ordering that survive upstream catalog refreshes.
- **Core-Managed Remote OTA & MicroSD Maintenance:** Upload ESP32-S3 `firmware.bin` builds with SHA-256 verification, push 1-click updates or rollbacks, track flashing progress, and remotely prune or purge bedside Touch MicroSD artwork caches.
- **Child-Friendly Visual Catalogs:** Formats complex library trees into clean 160×254 book cards and 160×160 podcast squares with vibrant custom artwork and track icons.
- **Granular Child Profiles & RBAC:** Enforce content curation, allowed audio categories, per-child rotation limits, Trusted LAN Sitter guest access, and `admin` vs `member` household user accounts.
- **PIN-Protected Grown-Ups Portal & Travel Safety:** 4-digit PIN gate, locked bedroom speakers, `✈️ AWAY` subnet proximity detection, and integrated Tablet Kiosk serving (`/kiosk/`).

---

## 📚 Documentation Navigation

Detailed guides and specifications are organized in the following sections:

- **[Installation & Setup](Installation-and-Setup)**: Docker Compose, bare-metal Python installation, and `.env` configuration.
- **[Configuration Reference](Configuration-Reference)**: Environment variables, `database/` package, Schema v16 tables, and persistent volumes.
- **[Yoto Developer App & OAuth Setup](Yoto-Developer-App-&-OAuth-Setup)**: Registering a Public Client on `dashboard.yoto.dev` and completing in-browser PKCE authorization.
- **[Audiobookshelf Configuration](Audiobookshelf-Configuration)**: Connecting Audiobookshelf, scoping per-child accounts/tags, and bi-directional progress sync.
- **[Mobile Parent Portal User Guide](Parent-Portal-User-Guide)**: Using the 4-tab `/` mobile portal (Player controls, Library, Cards, Yoto Cloud Playlists, and Token Lockout).
- **[Admin Portal User Guide](Admin-Portal-User-Guide)**: Managing profiles, Yoto series overrides, device quarantine, firmware OTA upgrades, and MicroSD cache tools.
- **[Audio Streaming & Offline Playback](Audio-Streaming-&-Offline-Playback)**: On-the-fly `ffmpeg` HTTP 206 transcoding, silence-snapped cuts, native Yoto MQTT, and series-aware LRU pruning.
- **[16x16 Pixel Art & Chapter Studio](16x16-Pixel-Art-&-Chapter-Studio)**: Multi-tier community & AI icon generation, chapter number overlays, and `/s/icon/*` serving.
- **[Reverse Proxy & SSL Publishing](Reverse-Proxy-&-SSL-Publishing)**: Safely exposing `/s/*` via Cloudflare Tunnels or NGINX Proxy Manager for roaming playback while keeping `/admin` private.
- **[SSO & Identity Providers](SSO-and-Identity-Providers)**: Step-by-step setup for Authentik (OIDC Auto-Discovery & ForwardAuth), Authelia, and Cloudflare Access.
- **[Tablet Kiosk & Browser Companion](Tablet-Kiosk)**: Deploying the browser-based touch interface on iPads, Android tablets, and wall mounts (`/kiosk/`) with resolution presets.
- **[Multi-Child Profiles & Content Curation](Multi-Child-Profiles-&-Curation)**: Setting up profiles, tag filtering, and child accounts.
- **[Catalog Rotation & Curation Matrix](Catalog-Rotation-and-Curation-Matrix)**: Deep dive into permission rules, atomic whole-series clustering, and deterministic daily discovery rotation.
- **[Network Topology & Multi-VLAN Proximity](Network-Topology-&-Multi-VLAN-Proximity)**: Cross-VLAN architecture, WAN egress matching, and travel proximity safety.
- **[Home Assistant Integration](Home-Assistant-Integration)**: *(Future Feature Consideration)* Planned MQTT auto-discovery, telemetry sensors, and media player controls.
- **[REST API Specification](REST-API-Specification)**: Comprehensive reference for all 131 REST routes across Core, Parent Portal, OTA, and Touch devices.
- **[Troubleshooting & FAQs](Troubleshooting-&-FAQ)**: Common errors, streaming checks, OAuth lockout recovery, database locks, and log diagnostics.

