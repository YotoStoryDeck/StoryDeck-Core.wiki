# Admin Console User Guide (`/admin`)

The **StoryDeck Core Admin Console** (`http://<core-server>:5055/admin`) gives administrators a web dashboard to organize libraries, set up **Listener Profiles**, monitor Yoto Players, approve bedside displays, and manage updates.

---

## 🔐 1. First-Time Setup & Household Accounts

- **Initial Setup Wizard:** On first boot, `/admin` opens a setup wizard to create your primary **Super Admin** account. Afterward, sign in at `/login`.
- **Self-Service Profile (`✏️ Profile`):** Any signed-in user can click **✏️ Profile** in the bottom-left sidebar on either `/` or `/admin` to change their display name, email, or password, or link their personal Audiobookshelf account (`🔗 Auto-Match ABS` or manual key).
- **Users & Access Management:**
  - Create or edit **Admin**, **Member**, and registered **Guest** accounts, link personal Audiobookshelf accounts, and protect the initial **Primary Super Admin** account from edits or deletion.
  - **Trusted LAN Guest Access (Optional):** Allow anyone on your home Wi-Fi to open the **Web Portal (`/`)** without signing in for player controls and Listener Profile browsing, while keeping **Cards**, **Playlists**, and `/admin` protected.
  - **Single Sign-On (Optional):** Configure **ForwardAuth** or **OpenID Connect (OIDC)** with providers such as **Authentik**, **Authelia**, **Keycloak**, **Pocket ID**, or **Cloudflare Access**. See **[SSO & Identity Providers](SSO-and-Identity-Providers)**.

---

## 🎧 2. Listener Profiles & Curation Matrix

- **Listener Profiles:** Create custom profiles with display names, custom avatars or monogram badges, Audiobookshelf user links, assigned Yoto Players, and one-click **🔄 Refresh Rotation** re-rolls.
- **Discovery & Display Limits:** Set a focused rotation limit for **StoryDeck Touch** displays (default `60`), a separate limit for **Tablet Kiosks** (default `0` = unlimited), a daily rotation hour, and an option to hide cards you physically own.
- **Curation Matrix (`/admin` Library Tab):**
  ```mermaid
  flowchart LR
      Library["Master Audiobookshelf & Yoto Library"] --> Matrix["Curation Matrix View"]
      Matrix -->|"Allow / Exclude / Highlight"| DisplayA["Listener Display A"]
      Matrix -->|"Allow / Exclude / Highlight"| DisplayB["Listener Display B"]
  ```
  - Toggle single items or bulk-select titles to **Allow**, **Exclude**, **Highlight (`★`)**, or **Inherit** shared rules.
  - Track **Physical vs. Digital** card ownership (`🎴 Physical` / `📱 Digital`), filter by source, and use **📚 Series / 📚 Set Series** to organize Yoto Retail and MYO cards into ordered custom series.

*(Bedtime sleep timers and device locks are managed in each display's **Settings Menu** using the 4-digit **Settings PIN**. Player day/night volume limits are configured in the official Yoto app.)*

---

## 📟 3. Hardware Displays, OTA Updates & Settings

- **Approval & Quarantine:** New StoryDeck Touch screens and Tablet Kiosks appear in a pending queue until approved, where you can rename them, assign a default Listener Profile, lock playback to one speaker, or push a custom **Settings PIN**.
- **Remote Touch Updates & Cache Tools:** Upload ESP32 firmware binaries (`firmware.bin`), push 1-click updates or rollbacks, monitor update progress, and clear stale Touch MicroSD artwork caches.
- **System Settings:** Configure Yoto OAuth connection, optional Audiobookshelf server details, travel proximity detection (`✈️ AWAY`), and automatic library refresh intervals.
