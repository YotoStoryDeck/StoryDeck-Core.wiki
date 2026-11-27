<p align="center">
  <img src="images/storydeck-icon.svg" alt="StoryDeck Logo" width="96" height="96">
</p>

# Welcome to StoryDeck Core

**StoryDeck Core** is the central home audio hub for the StoryDeck ecosystem. Inside a single self-hosted container, it connects your **Yoto Players**, optional **Audiobookshelf** library, **Tablet Kiosks**, and **StoryDeck Touch** displays—giving every listener a clean, curated catalog and giving you easy control from any browser.

---

## 🏛️ System Overview

```mermaid
flowchart TD
    subgraph Clients["StoryDeck Screens & Portals"]
        TouchESP32["StoryDeck Touch\n(Bedside Touchscreen)"]
        TouchWeb["Tablet Kiosk\n(/kiosk/)"]
        WebPortal["Web Portal & Admin\n(/ & /admin)"]
    end

    subgraph Core["StoryDeck Core (Port 5055)"]
        Hub["StoryDeck Core Hub\nProfiles, Cards, Playback & Artwork"]
    end

    subgraph Providers["Audio Services"]
        ABS["Audiobookshelf\n(Optional Audiobook Library)"]
        YotoCloud["Yoto Cloud & Players"]
    end

    TouchESP32 --> Hub
    TouchWeb --> Hub
    WebPortal --> Hub
    Hub <--> ABS
    Hub <--> YotoCloud
```

---

## 🚀 Key Capabilities

- **Web Portal (`/`) & Admin Console (`/admin`):** Control any Yoto Player from your phone or computer (volume, playback speed, `±30s` skip, chapters, sleep timers, Continue Listening), browse unified Audiobookshelf + Yoto libraries, and pair or manage physical Make-Your-Own (MYO) cards.
- **Built-In Streaming & Offline Cards:** Stream audiobooks straight to Yoto Players with automatic resume, or build offline MYO cards (**Next 5 Hours**, **Whole Book**, or **Whole Series** with automatic advancement) while keeping recent books cached on your player for travel.
- **Self-Contained Tablet Kiosk (`/kiosk/`):** Turn any modern iPad (`iPadOS 14+`), Android tablet, Fire tablet, or desktop browser into a standalone audio jukebox with shared Listener Profiles, instant search, source filters, Recently Played history, Night Clock, and a PIN-protected **Settings Menu**.
- **Listener Profiles & Content Curation:** Tailor separate libraries, discovery limits, and ordered series per Listener Profile, group Yoto cards into custom series, and protect Settings behind a 4-digit **Settings PIN**.
- **Access Roles, Single Sign-On & Touch Fleet Management:** Supports **Admin**, **Member**, and optional **Trusted LAN Guest** access, optional Single Sign-On (`OIDC` / `ForwardAuth`), personal Audiobookshelf account matching, 1-click hardware approval and firmware updates, and travel proximity detection (`✈️ AWAY`).

---

## 📚 Documentation Navigation

- **[Installation & Setup](Installation-and-Setup)**: Docker Compose, local Python setup, and `.env` configuration.
- **[Configuration Reference](Configuration-Reference)**: Environment variables, settings overview, and persistent data folders.
- **[Yoto Developer App & OAuth Setup](Yoto-Developer-App-&-OAuth-Setup)**: Connecting your Yoto account in Admin Settings.
- **[Audiobookshelf Configuration](Audiobookshelf-Configuration)**: Connecting Audiobookshelf, linking Listener accounts, and syncing progress.
- **[Web Portal User Guide](Web-Portal-User-Guide)**: Controlling players, browsing libraries, pairing MYO cards, and managing playlists from `/`.
- **[Admin Portal User Guide](Admin-Portal-User-Guide)**: Managing Listener Profiles, curation rules, Yoto series overrides, hardware displays, and firmware updates.
- **[Audio Streaming & Offline Playback](Audio-Streaming-&-Offline-Playback)**: Streaming audiobooks, Next 5 Hours / Whole Book / Whole Series offline cards, and flash cache retention.
- **[16x16 Pixel Art & Chapter Studio](16x16-Pixel-Art-&-Chapter-Studio)**: Custom and automated 16×16 chapter icon artwork for Yoto cards.
- **[Reverse Proxy & SSL Publishing](Reverse-Proxy-&-SSL-Publishing)**: Publishing streaming endpoints safely with Cloudflare Tunnels or NGINX Proxy Manager.
- **[SSO & Identity Providers](SSO-and-Identity-Providers)**: Configuring Authentik, Authelia, Pocket ID, or Cloudflare Access Single Sign-On.
- **[Tablet Kiosk](Tablet-Kiosk)**: Setting up `/kiosk/` on iPads, Android tablets, Fire tablets, and wall mounts.
- **[Profiles & Curation](Profiles-and-Curation)**: Creating Listener Profiles, tag filters, and physical card options.
- **[Catalog Rotation & Curation Matrix](Catalog-Rotation-and-Curation-Matrix)**: How allow/exclude/highlight rules, series clustering, and daily discovery rotation work.
- **[Network Topology & Multi-VLAN Proximity](Network-Topology-&-Multi-VLAN-Proximity)**: Cross-VLAN connectivity and `✈️ AWAY` travel protection.
- **[Home Assistant Integration](Home-Assistant-Integration)**: Planned Home Assistant sensors and controls.
- **[REST API Specification](REST-API-Specification)**: Endpoint reference for integrations and automation.
- **[Troubleshooting & FAQs](Troubleshooting-&-FAQ)**: Solutions for common setup, streaming, and connection issues.
