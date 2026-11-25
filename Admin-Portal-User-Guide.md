# Web Admin Portal Guide

The **StoryDeck Core Web Admin Dashboard** provides a responsive web interface for parents to curate audiobook catalogs, assign cards to children's profiles, monitor active Yoto player telemetry, and configure system integrations.

Access the dashboard at:
```
http://<core-server-ip>:5055/admin
```

---

## 🔐 1. Authentication & Initial Onboarding

To secure configuration and library curation from unauthorized changes:

### First-Run Master Admin Setup:
- When you first visit `http://<core-server-ip>:5055/admin`, StoryDeck Core detects that zero administrative accounts exist and presents the **Initial Setup Wizard** (`/admin/setup`).
- You will be prompted to create the primary **Master Administrator** account:
  - **Username:** Your admin username (e.g. `admin`).
  - **Password:** A secure administrator password (hashed with `scrypt` and stored in SQLite).
  - **Display Name:** Parent or administrator friendly name.
- Once created, household members sign in at the primary login page (`/login`, with `/admin/login` kept as an alias). When ForwardAuth or OIDC is enabled, the login modal automatically renders a dynamic **Sign in with [Provider]** button alongside local credentials, routing non-admin users (`member`/`guest`) to `/` and admins to `/admin` when requested.
- Active sessions are maintained via secure, HTTP-only session cookies with automatic inactivity timeouts.

> [!NOTE]
> **Centralized Sidebar, Self-Service Profile Modal & Dedicated Users & Access:**  
> Both the Admin Console (`/admin`) and the Parent Portal (`/`) render from a single shared Jinja partial (`templates/_sidebar_and_profile_modal.html`) and script (`static/js/sidebar.js`). Clicking **✏️ Profile** in the bottom-left sidebar on either `/` or `/admin` opens the same self-service **Edit My Profile** modal (`#portalEditProfileModal`), where signed-in users can update their display name, email, password, or link/recreate/unlink their personal Audiobookshelf account. Household accounts, Trusted LAN / Sitter access, and SSO integration (Authentik, Authelia, OIDC) are managed on the dedicated **Users & Access** page.

---

## 👥 1.5 Users & Access Management (Users & Access Page)

The dedicated **Users & Access** page manages household accounts, guest access, and Single Sign-On:
- **Primary Super Admin Protection:** The first administrator account created during initial setup is designated as the **Primary Super Admin** and cannot be edited, demoted, or deleted by other administrators.
- **3-Tier User Roles, Audiobookshelf Account Linking & Profile Management:** Click **➕ Add User** to create accounts (or **✏️ Edit** on any row) using the unified User modal supporting **`Guest`**, **`Member`**, **`Admin`**, and (when signed in as a Super Admin) **`Super Admin`** roles, `Local` or `SSO` auth sources (`SSO` appears when ForwardAuth or OIDC is enabled), and **🎧 Audiobookshelf Account Linking** (**🔗 Auto-Match ABS** by email/username with automatic scoped API key minting, **🔄 Recreate Key**, **Unlink** with automatic old-key deletion on ABS, or **Advanced: Paste Custom ABS API Key**). Signed-in administrators can also edit their own profile or sign out from the bottom-left sidebar (**✏️ Profile** / **🚪 Log Out**).
- **Trusted LAN / Sitter Access:** Toggle local Wi-Fi guest access so parents and babysitters on your home network can open the Parent Portal (`/`) with unregistered `guest` access (`is_lan_guest: true`, using Core's Master ABS key) without signing in while keeping Cards, Playlists, and `/admin` protected.
- **Single Sign-On (Authentik, Authelia & Cloudflare Access):** Expand the collapsible **🛡️ SSO & Identity Provider** card to configure universal role/matching policy (Auto-Link `Email → Username`, Auto-Add, Member Group, Admin Group), Reverse-Proxy ForwardAuth (with **🔍 Check Proxy Headers** and collapsible **⚙️ Header Mapping Settings**), or **OpenID Connect (OIDC) Auto-Discovery** (`/.well-known/openid-configuration` with a **🔍 Test Auto-Discovery** button). See **[SSO & Identity Providers](SSO-and-Identity-Providers)** for step-by-step setup instructions.

---

## 🧒 2. Profiles Management (Profiles Tab)

Under the **Profiles** tab, parents can create and customize profiles for each child in the family:

- **Name:** Child's name (e.g., *Alex*).
- **Avatar:** Select an icon or upload a custom avatar picture.
- **Assigned Yoto Player:** Link to the specific physical Yoto player in their bedroom.
- **Audiobookshelf Account:** Associate with that child's ABS user for better card tagging and child-specific catalog curation.
- **Card & Library Assignment:** Define default library access rules for that child's profile.
- **Card Rotation & Discovery Summary:** Each card displays the active card limit, scheduled rollover hour, and physical card hiding state.
- **Instant Rotation Re-Roll (`🔄 Refresh Rotation`):** A dedicated button on each profile card instantly clears cached rotation seeds and generates a fresh daily discovery pool for that child without opening modals.

*(Note: Bedtime sleep timer countdowns and device lock controls are managed directly on the physical hardware via the Grown-Ups PIN menu on the StoryDeck Touch appliance. Volume limits and day/night volume ceilings are configured natively in the official Yoto app).*

---

## 📚 2. Library & Curation Matrix (Library Tab)

The **Library Tab** provides the central catalog and permission management for StoryDeck Core:

```mermaid
flowchart LR
    Library["Master Audiobookshelf & Yoto Library"] --> Matrix["Curation Matrix View"]
    Matrix -->|"Toggle Switch"| KidA["Alex's Bedside Display"]
    Matrix -->|"Toggle Switch"| KidB["Sam's Bedside Display"]
```

### Features:
- **Mass Toggle Permissions:** A spreadsheet-style grid displaying all audiobooks alongside child profile columns. Toggle a checkbox to instantly grant or revoke access.
- **Batch Permissions & Multi-Select:** Select multiple audiobooks and grant or revoke access across profiles with a single action (`POST /api/admin/curation/batch-permissions`).
- **Batch Highlights:** Pin seasonal or favorite books to the top of catalog grids in bulk (`POST /api/admin/curation/batch-highlight`).
- **Shared Household Rules:** Define global inheritance switches (`POST /api/admin/curation/shared-rule`) for family content, including automatic sharing of purchased retail Yoto cards (`include_all`) and Make Your Own playlists (`include_myo_by_default`).
- **Physical Card Ownership Tracking (`has_physical`):**
  - All Yoto cards are digitally accessible; the **Physical** toggle indicates whether a physical plastic card is also owned in a bedroom card binder or stand.
  - In the Library table, each item displays a dedicated **Physical** toggle button (`🎴 Physical` / `📱 Digital`).
  - Use the top filter dropdown to filter the catalog by **All Ownership**, **Physical Owned Only**, or **Digital Only**.
  - Bulk actions allow mass-marking selected cards as Physical or Digital with a single click.

- **Profile Rotation & Discovery Settings:**
  - **Touch Device Limit (`catalog_rotation_limit`):** Numeric input (default: 60 cards) defining the maximum number of items loaded into bedside ESP32 controller displays. Lower inventory yields faster boot times and eliminates scroll lag.
  - **Tablet Kiosk Limit (`kiosk_catalog_limit`):** Numeric input (default: 0 = Unlimited) defining the maximum items delivered to tablet kiosks and browser companions. Set to 0 to show the entire permitted library.
  - **Daily Rotation Refresh Hour (`catalog_rotation_hour`):** Configurable hour (0–23, default: 3 for 3:00 AM) when the discovery pool rolls over with a fresh deterministic rotation.
  - **Hide Physical Cards Toggle (`hide_physical`):** When enabled, cards with physical copies in bedroom stands are completely omitted from the touchscreen catalog, dedicating the touchscreen to digital-only discovery.
  - **Refresh Rotation Button:** Situated directly on each child's profile card in the **Profiles** tab (`🔄 Refresh Rotation`), allowing one-click immediate discovery re-rolls.

- **Catalog Tab Organization:** Content automatically groups into top-level **All** and **Series** navigation tabs on the Touch screen, allowing children to browse either their full library or grouped book series without manual tagging.
- **Yoto Card Manual Series & Sequence Overrides (`📚 Series` / `📚 Set Series`):**
  - Unlike Audiobookshelf books, commercial Yoto cards and MYO playlists lack structured series tags upstream. Click **`📚 Series`** on any Yoto row to assign a series name (with `<datalist>` autocomplete across all existing series) and book number (including decimals such as `1.5`), clear to Standalone, or click **`↩ Revert to Auto`**.
  - Select multiple Yoto rows and click **`📚 Set Series`** in the floating bulk toolbar to open the **Drag-and-Drop Series Sequencer**, reorder books with `[≡]` handles or `[▲]`/`[▼]` buttons, auto-number `#1..N` (or set custom decimals), and save atomically. Parent overrides live in `media_series_overrides` and survive upstream catalog refreshes.
- **Search & Filter:** Instantly filter by title, author, series, physical ownership, or source (`Audiobookshelf`, `MYO`, `Yoto Retail Cards`).
- **Chapter Artwork Studio:** Click on any title to inspect, upload, or generate custom 16×16 pixel icons (`/api/admin/media/<media_id>/tracks`) and auto-match icons against the local library.

---

## 📟 3. Hardware Displays & Bedside Controllers (Hardware Tab)

The **Hardware Displays Tab** provides centralized device registration, quarantine management, profile assignment, and security controls for all physical StoryDeck Touch ESP32 appliances and Web Kiosks in your home:

### 3.1 Device Self-Announcement & Quarantine
When a StoryDeck Touch device powers on and connects to Wi-Fi, it announces its presence to StoryDeck Core via `POST /api/devices/register`:
- **Immediate Quarantine:** Unregistered devices are placed into quarantine (`is_approved = 0`) to prevent unauthorized network clients from accessing child libraries or audio streams.
- **On-Screen QR Code:** The bedside display generates a QR code pointing directly to `http://<core-server-ip>:5055/admin/settings#hardware`.
- **Pending Devices Table:** Parents see the pending device appear immediately in the Hardware Displays table with its MAC address, IP address, firmware version, and connection timestamp.

### 3.2 Approving & Provisioning a Display
1. In the **Hardware Displays** tab, locate the device under **Pending Approval**.
2. Select the **Assigned Child Profile** (e.g., *Sam* or *Alex*) from the profile dropdown.
3. Enter a friendly **Room / Device Name** (e.g., *Nursery Bedside Display*).
4. Optionally configure a **Player Lock** (locks playback commands permanently to that room's physical Yoto player, regardless of profile switches).
5. Click **Approve Display**.

### 3.3 Instant Token Issuance & Polling Handshake
- Upon approval, StoryDeck Core generates a unique, cryptographically isolated `jwt_secret` for the device and provisions a rotating JWT token pair (`access_token` and `refresh_token`).
- The Touch display polls every 10 seconds via `pairing_poll_cb`. As soon as Core returns `HTTP 200 (Approved)`, the display dismisses its pairing screen and loads the child's personalized catalog within seconds!

### 3.4 Device Security, Remote OTA Firmware & MicroSD Cache Maintenance
- **Single Device & Fleet Ping:** Click **📡 Ping** on a device (`GET /api/admin/devices/<mac_address>/ping`) to test live LAN reachability and update `last_seen`, or **📡 Ping All** in the toolbar to probe all registered devices sequentially.
- **Firmware Repository, Upstream Touch Release Tracking & 1-Click Remote OTA / Rollback:**
  - Inside the **Firmware Repository (Remote OTA)** card, click **🔄 Check Upstream Releases** to query `YotoStoryDeck/StoryDeck-Touch` GitHub Releases (with an opt-in **Include Pre-Releases** toggle), inspect formatted Markdown release notes (500-character preview with a full-notes modal), and trigger a **1-click download** directly into Core's local firmware repository — or click **📦 Upload Firmware (.bin)** (`POST /api/admin/firmware/upload`) to manually catalog ESP32-S3 binaries with `0xE9` magic-byte and SHA-256 verification.
  - Open any Touch device's status menu and select **🚀 Push Firmware / Rollback** (`POST /api/admin/devices/<mac_address>/update`) to push a new build or revert to a previous release, or click **🚀 Update All Touch** (`POST /api/admin/devices/update-all`). Flashing progress (`pending`, `downloading`, `flashing %`, `rolled_back`) polls every 3 seconds automatically.
- **Remote Touch MicroSD Cache Controls:** From any approved Touch device menu, trigger **💾 Check MicroSD Status** (`/cache/status`), **🧹 Prune MicroSD Orphans** (`/cache/prune`), or **🗑️ Purge MicroSD Cache** (`DELETE /cache`), automatically relaying your device's Parent PIN over the LAN.
- **Remote Revocation & Security:** Click **🔒 Revoke Access** (`POST /api/admin/devices/<mac_address>/revoke`) to increment `token_version` and return the display to quarantine, update its 4-digit PIN via **⚙️ Edit**, or **🧹 Prune Inactive** (`POST /api/admin/devices/prune`).

---

## ⚙️ 4. Settings, Diagnostics & Upstream Connections (Settings Tab)

The **Settings & Diagnostics Tab** provides comprehensive configuration and live health checks without editing files or restarting containers:
1. **API & Hardware Security:** View, copy, or regenerate the Broker Master API Key (`master_api_key`), and monitor the live **Core Version / Upstream Update Checker**.
2. **Preferences & Catalog Defaults:** Configure catalog rotation defaults and core system preferences (user accounts, Trusted LAN / Sitter access, and SSO settings live on the dedicated **Users & Access** page).
3. **Upstream Health, Yoto OAuth PKCE & Diagnostics:**
   - **Yoto Play Cloud (API & OAuth):** Enter your Public Client `Yoto Client ID`, click **🔗 Connect Yoto (OAuth)** to run the 1-click browser PKCE handshake (which persists your rotating `Refresh Token` in SQLite for the built-in MQTT & streaming engine), and run **🔌 Test Connection**.
   - **Audiobookshelf, Master Key Admin Check, Self-Service Toggle, Tinker Icons & AI Art:** Test reachability, verify via the live **Master Key Permission Banner** (`GET /api/admin/abs/permission-status`) whether your Master ABS API key has `root` or `admin` permissions for automatic per-user/per-profile API key generation, toggle **`Allow users to self-link & auto-generate ABS API keys`** (`abs_allow_user_self_service_key_gen`), configure default profile tags (`Children`), inspect server tags, or purge cached cover thumbnails.

