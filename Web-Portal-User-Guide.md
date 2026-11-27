# Web Portal User Guide (`/`)

The **StoryDeck Web Portal** (`http://<core-server>:5055/`) is a mobile-friendly web app for controlling household Yoto Players, browsing curated libraries, and managing Make-Your-Own (MYO) cards from any phone or computer.

---

## 🔐 1. Access & Sign-In

- **Trusted LAN Guest Access (Optional):** When enabled in **Admin → Users & Access**, anyone on your home Wi-Fi can open `/` without signing in to use **Player** controls and browse Listener Profile libraries—while **Cards**, **Playlists**, `[ All Household Library ]`, and **Admin Console** remain hidden.
- **Signed-In Accounts (`member` / `admin`):** Click **🔐 Sign In** in the left sidebar (supports local accounts or Single Sign-On) to unlock **Cards**, **Playlists**, and full household library browsing. Admins also see the **Admin Console (`/admin`)** link.
- **Your Profile & Personal Audiobookshelf (`✏️ Profile`):** Any signed-in user can open **✏️ Profile** from the sidebar to update their name/password or link their personal Audiobookshelf account (via **🔗 Auto-Match ABS** or a manual key). Once linked, a **`🎧 <Name> (My ABS)`** card appears in the Profile switcher so you can listen to your own Audiobookshelf library and sync your personal progress.

### Yoto Connection Banner
If StoryDeck Core's Yoto sign-in expires or needs setup, a warning banner appears at the top and interactive controls pause until re-connected under **Admin → Settings → Yoto Play Cloud → Connect Yoto (OAuth)**.

---

## 📱 2. The 4 Web Portal Sections

### 1. Player (`🎛️`)
Remote control for any online Yoto Player:
- **Listener & Player Switchers:** Pick a **Listener Profile** from the avatar strip and choose which **Target Yoto Player** (`🟢 Online`, `🔴 Offline`, or `✈️ AWAY`) receives playback.
- **Live Now Playing:** Shows cover art, current chapter, playback source (`Retail Card`, `Streaming`, or `Offline`), progress bar with interactive scrub seeking, `±30s` skip, playback speed (`0.75x–2.0x`), volume slider (capped at the player's Yoto App day/night limit), and quick `15m`/`30m`/`45m`/`60m` sleep timers.
- **Continue Listening:** Jump right back into recently played titles for the active profile with one tap.

### 2. Library (`📚`)
Browse the combined **Audiobookshelf + Yoto** library for the selected Listener Profile (or `[ 📚 All Household Library ]` when signed in):
- **Search & Filters:** Filter by source (**All**, **Audiobookshelf**, **Yoto Cards & MYO**), browse by **Series**, or sort alphabetically or by **Series Order** (`#1, #2, ...`).
- **Tap Any Book for Options:** Preview chapters, see your suggested resume chapter/track, pick a delivery mode (**Profile Default**, **Streaming**, **Offline — Next 5 Hours**, **Offline — Whole Book**, or **Offline — Whole Series**), optionally follow an entire series in order, and play immediately or assign to a card slot.

### 3. Cards (`💳`)
Manage physical MYO cards and profile playback slots:
- **Pair Physical Cards (`🔗 Pair Physical Card`):** Insert any blank or editable MYO card into an online Yoto Player to pair it as a Profile card or shared Fleet card, give it a permanent nickname (such as *"Roadtrip Card"*), and switch modes (`Streaming` vs `Offline`) anytime.
- **Offline Build Progress & Controls:** Track live upload progress and pause, stop, resume, retry, cancel, adjust per-card speed, enable **Keep Own Place** (local progress independent of shared Audiobookshelf progress), or **`📌 Pin`** favorites so they stay protected from cache cleanup.

> [!NOTE]
> If you link a physical MYO card to a different playlist inside the official **Yoto mobile app**, click **🔄 Re-Pair** on that card row while the card is in the player so StoryDeck Core picks up its updated card ID.

### 4. Playlists (`☁️`)
View and clean up virtual playlists stored in your Yoto Cloud account—filter between **All**, **StoryDeck Caches**, **Custom / External**, and **Pinned**, pin favorites to protect them, delete old playlists, or run **Prune StoryDeck Caches** to free up space.

---

## 🔗 Related Guides
- **[Admin Portal User Guide](Admin-Portal-User-Guide)**
- **[Audio Streaming & Offline Playback](Audio-Streaming-&-Offline-Playback)**
