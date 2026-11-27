<p align="center">
  <img src="images/storydeck-icon.svg" alt="StoryDeck Logo" width="96" height="96">
</p>

# Tablet Kiosk & Browser Companion

StoryDeck is not limited to physical ESP32-S3 microcontroller hardware. The **Tablet Kiosk** (`/kiosk/`) brings the exact same child-friendly touchscreen experience to any modern web browser, iPad, Android tablet, or Fire HD tablet—whether used on a nightstand, tabletop, or wall mount.

Because the Tablet Kiosk is bundled and packaged directly with **StoryDeck Core** in `static/kiosk/`, it requires zero extra container installations or compilation steps. It is served instantly from `http://<core-ip>:5055/kiosk/`.

---

## 🌐 1. Overview & Architecture

```mermaid
flowchart TD
    subgraph BrowserClients["Client Endpoints"]
        KioskTablets["Tablets & Wall Mounts\n(iPad / Fire HD / Android)"]
        DesktopBrowsers["Desktop Browsers\n(Chrome / Safari / Firefox)"]
    end

    subgraph CoreHub["StoryDeck Core Hub (:5055)"]
        KioskApp["Tablet Kiosk SPA Engine (static/kiosk/)\n(HTML5 / CSS3 / Vanilla JS)"]
        CoreAPI["REST API & Thumbnail Proxy"]
    end

    subgraph Targets["Target Audio Speakers"]
        YotoDevice["Physical Yoto Player / Mini"]
        BrowserAudio["In-Browser Local Audio Output"]
    end

    BrowserClients --> KioskApp
    KioskApp <--> CoreAPI
    CoreAPI --> YotoDevice
    KioskApp -.-> BrowserAudio
```

The Tablet Kiosk client is served directly by StoryDeck Core from `static/kiosk/` without requiring external node runtimes or client-side build tools. It runs fullscreen on bedside, tabletop, or wall-mounted touch tablets, and can also be previewed on desktop browsers with optional resolution presets (`?tablet10`, `?tablet8`, `?tablet43`).

### Multi-Kiosk Registration & Bookmarking Your Device Link
Each browser or tablet that opens `/kiosk/` automatically generates a unique random Device ID (e.g., `kiosk-a3f9c21b`), stores it locally, and updates the browser address bar to include `?device_id=kiosk-a3f9c21b`:
1. **Register & Approve:** On first visit, the new tablet appears under **Pending Approval** in **Admin → Hardware Displays (`/admin#hardware`)**. Approve it, assign a child profile or player lock, and give it a friendly room name.
2. **Bookmark or Add to Home Screen:** Once approved, bookmark the page (or tap **Add to Home Screen** on iPad/Android). Because `?device_id=...` is automatically included in the URL, opening that bookmark will always reconnect as the exact same registered device — even if browser cache is cleared later.
3. **Copy Anytime:** You can also view and copy your tablet's bookmarkable Kiosk URL inside the hidden **Grown-Ups → Network / Device** tab.
4. **Optional Custom ID / Name:** Power users or multi-window testers can also pass `?device_id=kiosk-playroom&name=Playroom+iPad` directly in the URL.

---

## 🤹 2. Multi-Child Profile Switcher (Tablet Kiosk Feature)

Unlike dedicated bedside ESP32-S3 appliances—which are assigned to a specific child's bedroom and boot directly to their catalog—the **Tablet Kiosk** (`/kiosk/`) is designed for shared communal spaces (such as playrooms, living rooms, or kitchen counters).

To serve multiple siblings on a single shared screen, the Tablet Kiosk includes an interactive **Landing & Profile Switcher Screen**:

```mermaid
flowchart TD
    Landing["Landing Screen\n('Who is listening today?')"] -->|"Tap Avatar"| Catalog["Personalized Catalog Grid\n(Filtered to Child's Curated Library)"]
    Catalog -->|"Tap Header Avatar"| Landing
```

### Key Features of the Kiosk Profile Engine:
1. **Time-Aware Greeting:**
   - Children are greeted with warm, time-sensitive greetings when approaching the tablet:
     - `"Good Morning!"` (06:00 – 12:00)
     - `"Good Afternoon!"` (12:00 – 17:00)
     - `"Good Evening!"` (17:00 – 20:00)
     - `"Night Owl 🌙"` (20:00 – 06:00)
2. **Interactive Avatar Bubbles:**
   - Displays circular avatar buttons for each configured child in the household (e.g., *Alex*, *Sam*, *Jordan*), complete with custom avatars uploaded in Core Admin.
3. **Instant Age-Appropriate Curation:**
   - Tapping a child's portrait loads their personalized catalog immediately, hiding older-sibling chapter books or unassigned media.
4. **Header Profile Badge:**
   - On the tablet kiosk, the top navigation header displays the active child's avatar badge. Tapping this badge returns to the profile selection screen so siblings can take turns without parent intervention.

---

## 📱 3. Resolution Presets & Custom Viewport Sizing

By default, `/kiosk/` fills 100% of the tablet browser window (fluid scaling). For fixed tablet stands, wall installations, or specific screen ratios, you can lock the UI to fixed physical aspect ratios using query parameters:

### Supported Resolution Presets

| Query Parameter | Display Resolution | Target Device / Use Case |
| :--- | :--- | :--- |
| **`?tablet10`** | **1280 × 800** (16:10) | Standard 10" Android tablets & Fire HD 10 *(Recommended)* |
| **`?tablet8`** | **1024 × 600** (16:9.4) | Compact 7" / 8" Fire HD 8 tablets |
| **`?tablet43`** | **1024 × 768** (4:3) | Apple iPad (standard, Air, mini in landscape) |
| **`?720p`** | **1280 × 720** (16:9) | Small monitors, smart displays, 720p HD panels |
| **`?1080p`** | **1920 × 1080** (16:9) | Full HD monitors, smart TVs, kitchen dashboards |
| **`?tablet10-hd`** | **1920 × 1200** (16:10) | High-DPI 10.1" and 11" Android tablets |
| **`?native`** or **`?esp32`** | **800 × 480** (5:3) | Exact hardware dimensions of the Waveshare ESP32-S3 |

### Custom Arbitrary Resolutions
You can also supply any arbitrary width and height using the `?WIDTHxHEIGHT` syntax:
```text
http://<core-server-ip>:5055/kiosk/?1024x768
http://<core-server-ip>:5055/kiosk/?1280x800
```
When a preset or custom resolution is specified, the layout dynamically centers within the browser window with an elegant dark matte letterbox border, maintaining optimal card aspect ratios without stretching.

---

## 🛠️ 4. Tablet Setup & Fullscreen Kiosk Options

To deploy an iPad, Fire tablet, or Android tablet as a dedicated children's bedside jukebox, desktop stand, or wall-mounted player, StoryDeck supports three distinct setup options:

| Option | Platform | Browser Header Removal | Extra Software Required | Recommended Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Option 1: Safari Standalone App** | Apple iPad (modern & iPad 2) | ✅ **Full Removal** (Apple Web App) | **None** (Native iOS) | Apple iPads & vintage hardware |
| **Option 2: Native "Install App" (PWA)** | Android & Fire OS (Chrome/Edge) | ✅ **Full Removal** (W3C Standalone) | **None** (Native Browser) | Clean, zero-tool Android setup |
| **Option 3: Fully Kiosk Browser** | Android & Amazon Fire OS | ✅ **Full Removal** + System Bars | Fully Kiosk App | Permanent stands & mounts (motion wake & auto-boot) |

---

### Option 1: Apple iPad — Native Standalone Web App (Safari "Add to Home Screen")
*Tested on modern iPadOS and legacy vintage hardware (including iPad 2 on iOS 9).*

Apple iOS supports standalone web applications natively. When added to the Home Screen, StoryDeck's built-in `<meta name="apple-mobile-web-app-capable" content="yes">` directive automatically **removes the Safari URL bar, navigation buttons, and bottom toolbar**, launching as a clean, edge-to-edge application.

1. **Open Safari**:
   - Navigate to `http://<core-server-ip>:5055/kiosk/?tablet43` (uses the `?tablet43` preset for standard 4:3 iPad displays).
2. **Create Fullscreen Standalone App (Header Bar Removal)**:
   - Tap the Safari **Share** icon (square with upward arrow).
   - In the share sheet, select **Add to Home Screen**.
   - Tap **Add** in the top-right corner.
   - **Result:** Tapping the newly created StoryDeck icon on your home screen launches the app in full standalone mode with zero browser chrome!
3. **Lock into Single-App Kiosk Mode (Guided Access)**:
   - Open **Settings → Accessibility → Guided Access** (or **Settings → General → Accessibility → Guided Access** on iOS 9 / iPad 2).
   - Toggle **Guided Access** to **On** and set a 4-digit Passcode.
   - Return to the Home Screen and open your **StoryDeck** app.
   - **Triple-click the Home button** (or the Top power button on iPads without a Home button).
   - Tap **Start** in the upper-right corner.
   - The iPad is now locked into StoryDeck. Children cannot swipe away, close the app, or access other iPad settings! To exit, triple-click the button and enter your Guided Access passcode.

---

### Option 2: Android & Amazon Fire Tablet — Native "Install App" (Chrome / Edge PWA)
*Zero extra software required; uses the built-in Web App Manifest (`manifest.json`).*

For parents who want a clean fullscreen experience on Android or Amazon Fire OS without installing third-party kiosk tools:

1. **Open Chrome or Edge**:
   - Navigate to `http://<core-server-ip>:5055/kiosk/?tablet10` (or `?tablet8` for 7"/8" Fire tablets).
2. **Install Standalone App**:
   - Tap the browser menu (`⋮` in the top-right corner).
   - Select **Install App** (or **Add to Home screen**).
   - Confirm by tapping **Install**.
3. **Launch in Standalone Mode**:
   - StoryDeck will be installed directly into your Android app drawer and home screen.
   - Launching StoryDeck from this icon opens it in `"display": "standalone"`, running edge-to-edge with **zero browser URL bar or tab strips**, matching the headerless iOS experience.

---

### Option 3: Android & Amazon Fire Tablet — Fully Kiosk Browser (Advanced Lockdown)
*Ideal for permanent installations requiring hardware power automation and strict physical lockdown.*

1. **Install Fully Kiosk Browser**:
   - Download **[Fully Kiosk Browser](https://www.fully-kiosk.com/)** from Google Play or sideload the APK onto Amazon Fire OS.
2. **Configure Settings**:
   - **Start URL:** Set to `http://<core-server-ip>:5055/kiosk/?tablet10` (or `?tablet8`).
   - **Kiosk Mode:** Enable to lock users inside the StoryDeck interface and hide the Android system navigation bar.
   - **Device Management:** Enable **Launch on Boot** so StoryDeck automatically re-opens if the tablet power cycles.
   - **Screen Off Timer:** Set display sleep after 5 minutes of inactivity.
   - **Motion Detection (Optional):** Enable acoustic or front-camera motion detection to automatically wake the screen when a child approaches the tablet!

---

## 💻 5. Desktop Browser Access (`/kiosk/`)

For parents and developers previewing the kiosk interface, managing cards, or testing multi-child profile switching without a tablet:

1. Open `http://<core-server-ip>:5055/kiosk/` in Chrome, Firefox, Safari, or Edge.
2. The kiosk renders edge-to-edge in full standalone mode, supporting mouse clicks, scroll wheels, and touch drag events.
3. Use query presets to test specific form factors (e.g., `?tablet10` for 1280×800 or `?tablet8` for 1024×600).
4. Fast hot-reload: edits to `storydeck-core/static/kiosk/` CSS and JS take effect upon standard browser refresh (`Ctrl+F5`).

---

## ⚡ 6. Tablet-Native Performance, Touch Controls & Offline Resilience

While the Tablet Kiosk originated as a browser-side analog of the 800×480 ESP32-S3 Touch appliance, its runtime is specifically tuned for iPad, Android, and Fire OS tablet hardware:

1. **Zero External CDN Dependencies:**
   - Typography (`Fredoka` variable `.woff2`) is self-hosted in `static/kiosk/fonts/fredoka-latin.woff2`, and profile/cover fallbacks use local SVG/monogram assets — preventing stalled first paint on air-gapped or LAN-only tablets.
2. **In-Place Telemetry & Stale-While-Revalidate Caching:**
   - **Single-Request Catalog Fetch:** Calls Core's combined `GET /api/kids/<child>/catalog` endpoint (with automatic `/abs` + `/yoto` fallback), preserves fetched track/chapter lists across refreshes, and caches catalogs per profile/device for instant switching with background revalidation.
   - **Zero 5s DOM Wipes:** Background telemetry polls pause automatically when `document.hidden === true` (`visibilitychange`), and patch only `.nowbar`, `.device-pill`, and `PlayerScreen.tick()` in-place rather than re-rendering the entire cover grid. All cover tiles use `loading="lazy" decoding="async"`.
3. **Hardware & Viewport Adaptation:**
   - **Screen Wake Lock & Fullscreen:** Grown-Ups **Display / Dim** includes a `Keep Screen Awake` Wake Lock toggle (`navigator.wakeLock`) and a 1-tap `Enter Fullscreen` / `Exit Fullscreen` toggle for browsers not launched as an installed PWA.
   - **Edge-to-Edge Safe-Area Sizing:** Uses `100dvh` with `env(safe-area-inset-*)` padding, `touch-action: manipulation`, `overscroll-behavior: contain`, `"orientation": "any"`, responsive CSS Grid cover scaling, stacked `@media (orientation: portrait)` layouts for Now Playing and Detail views, and viewport-scaled 7-segment Night Clock digits (`getDigitHeight()`).
4. **Touch Playback Controls & Library Discovery:**
   - **Pointer-Drag Scrub & `±30s` Skip:** Now Playing supports finger/pointer scrubbing on both the progress bar and volume slider (updating live via `requestAnimationFrame` and dispatching one seek/volume command on release), alongside `-30s` and `+30s` skip buttons.
   - **Server-Enforced Sleep Timers & Two-Tap Restart:** Bedtime sleep timers forward `action: "sleep_timer"` (`minutes`) to Core (`core/player_service.py`) so playback pauses even if the tablet locks; Grown-Ups **Restart Device** uses a non-blocking two-tap confirm instead of modal dialogs.
   - **Catalog Search & Recently Played:** Includes live client-side search (matching title, author, and series) plus `All` / `ABS` / `Yoto` source filter chips (automatically hidden when Audiobookshelf is not configured in Core), and populates **Recently Played** from both profile-scoped and player-scoped (`device:<id>`) playback history.

> [!NOTE]
> **Full ESP32-S3 Touch Compatibility:** Hardware Touch controllers continue using their dedicated lightweight `/api/kids/<child>/abs` and `/api/kids/<child>/yoto` feeds so microcontroller memory stays small, while Tablet Kiosk uses the additive `/api/kids/<child>/catalog` endpoint.
