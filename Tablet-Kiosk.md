<p align="center">
  <img src="images/storydeck-icon.svg" alt="StoryDeck Logo" width="96" height="96">
</p>

# Tablet Kiosk (`/kiosk/`)

Turn any modern iPad (`iPadOS 14+`), Android tablet, Amazon Fire tablet, or desktop browser into a dedicated, distraction-free **StoryDeck** touchscreen kiosk—no extra apps or separate servers needed. Just open `http://<core-ip>:5055/kiosk/`.

---

## 🌐 1. Getting Started & Device Registration

1. Open `http://<core-ip>:5055/kiosk/` in your tablet's browser. Each browser automatically remembers its own unique device ID in the URL (`?device_id=...`).
2. Approve the new tablet under **Admin → Hardware Displays (`/admin#hardware`)**, give it a friendly room name, and optionally assign a default Listener Profile or lock it to a specific Yoto Player.
3. Bookmark the page or add it to your Home Screen—keeping `?device_id=...` in the bookmark ensures the tablet always reconnects as the same approved screen.

---

## 🎧 2. Browsing, Search & Playback Features

- **Listener Profile Switcher:** A shared welcome screen with time-of-day greetings lets each listener tap their own avatar to view only their approved library. Tap the top-left profile badge anytime to switch back.
- **Fast Search & Filters:** Search across titles, authors, and series in real time, switch between **Catalog**, **Series**, and **Recently Played** tabs, and filter by source (**All**, **ABS**, or **Yoto**). When StoryDeck Core runs in Yoto-only mode without Audiobookshelf, Audiobookshelf filter buttons stay hidden automatically.
- **Touch Player & Sleep Timers:** Adjust playback position and volume smoothly by dragging the sliders or tapping `±30s`, pick individual chapters, and set quick sleep timers that keep counting on Core even if the screen locks.
- **Night Clock Screensaver:** After idle time, transitions into a dimmable bedtime clock with configurable hours and display sizes.
- **PIN-Protected Settings Menu:** Tap the gear icon (`⚙`) and enter your 4-digit **Settings PIN** to adjust sleep timers, target speaker locking, brightness, Keep Screen Awake, and full-screen mode.

---

## 📱 3. Optional Display Size Presets

By default, `/kiosk/` adapts automatically to your tablet screen. You can also append a preset if you want a fixed aspect ratio centered on a larger monitor:

| Query Parameter | Resolution | Best For |
| :--- | :--- | :--- |
| **`?tablet10`** | `1280 × 800` | Standard 10" Android & Fire HD 10 tablets |
| **`?tablet8`** | `1024 × 600` | Compact 7" / 8" tablets |
| **`?tablet43`** | `1024 × 768` | Standard 4:3 iPads |
| **`?1080p`** | `1920 × 1080` | Full HD monitors & kitchen displays |
| **`?WIDTHxHEIGHT`** | Custom | Any custom dimensions (e.g., `?1280x800`) |

---

## 🛠️ 4. Running Full-Screen on a Tablet

- **Apple iPad (`iPadOS 14+`):** Open `/kiosk/` in Safari, tap **Share → Add to Home Screen**, and launch from the new StoryDeck icon for a full-screen, browser-bar-free experience. Enable Apple **Guided Access** in iOS Settings to lock the iPad inside StoryDeck.
- **Android / Fire Tablet (Built-in PWA):** Open `/kiosk/` in Chrome or Edge and tap **Menu (`⋮`) → Install App** (or **Add to Home Screen**).
- **Android / Fire Kiosk Lockdown:** Apps such as **Fully Kiosk Browser** can launch `/kiosk/` automatically on boot and wake the screen on motion for permanent stands or wall mounts.
