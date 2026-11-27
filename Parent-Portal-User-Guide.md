# Mobile Parent Portal User Guide (`/`)

The **StoryDeck Core Parent Portal** (`http://<core-server-ip>:5055/`) is a mobile-first, 4-tab web application designed for everyday household listening control from phones and tablets—requiring no separate mobile app or external bridge container.

---

## 🔐 1. Access Model & Live Yoto Token Lockout

### Household Access (3-Tier Roles: `guest`, `member`, `admin`)
- **Trusted LAN / Sitter Access (`guest` with `is_lan_guest: true`):** When enabled in **Admin → Users & Access**, parents and babysitters on your home Wi-Fi can open `/` directly without signing in as an unregistered **LAN Guest** — giving access to **Player** controls and profile-scoped **Library** browsing (picking and playing books using Core's master Audiobookshelf key), while hiding **Cards**, **Playlists**, `[ All Household Library ]`, and **Admin Console**.
- **Signed-In Accounts (`guest` / `member` / `admin`):** Use the **🔐 Sign In** button in the bottom-left sidebar to sign in with a household account. Signed-in **Members** and **Admins** unlock full Parent Portal access (including **Cards**, **Playlists**, and `[ All Household Library ]`), while **Admins** also get direct access to the **Admin Console (`/admin`)**. Any signed-in user account (including registered `guest` accounts, `is_lan_guest: false`) can link their personal Audiobookshelf account for personalized listening progress.
- **Centralized Self-Service Profile & Audiobookshelf Linking (`✏️ Profile`):** Both the Parent Portal (`/`) and Admin Console (`/admin`) share a centralized sidebar and self-service **✏️ Edit My Profile** modal (`templates/_sidebar_and_profile_modal.html` + `static/js/sidebar.js`):
  1. **Auto-Link or Manual Link:** Click **🔗 Auto-Match ABS** (`POST /api/auth/abs/auto-match`) to match your StoryDeck email (priority 1) or username (priority 2) against Audiobookshelf and automatically mint a scoped `"Act on behalf of user"` API key (`POST /api/api-keys`), or expand **Advanced: Paste Custom ABS API Key** to paste and verify (`🔍 Detect Key`) a manual key against `GET /api/me`.
  2. **Unlink or Force Recreate Key (Automatic Old-Key Cleanup):** Once linked, the modal displays **`Linked: <abs_username>`** alongside **🔄 Recreate Key** and **Unlink** (`POST /api/auth/abs/unlink`) buttons. Both **Unlink** and **🔄 Recreate Key** extract the exact `keyId` from the stored ABS API key JWT payload and delete the old API key from Audiobookshelf (`DELETE /api/api-keys/<id>`) so orphaned keys never accumulate (during recreation, the new key is minted first so a failed call never wipes out an existing working key).
  3. **Admin Policy Toggle:** Administrators can optionally disable user self-service ABS key generation in **Admin → Settings → Audiobookshelf** (`Allow users to self-link & auto-generate ABS API keys`), requiring an Admin to manage user ABS links in **Admin → Users & Access**.
- **Personal Listening on Any Target Player (`🎧 My ABS Account`):** When a signed-in user has linked their Audiobookshelf account, the **Profile Avatar Carousel** on the **Player** and **Library** tabs includes a **`🎧 <Name> (My ABS)`** tile (`__user__`). Selecting it switches the **Library** and **Continue Listening** shelf to the signed-in adult's full personal Audiobookshelf library and routes playback (`use_user_abs: true`) to the selected **Target Player** while syncing listening progress to the user's personal ABS account instead of a child profile.

### Yoto API Token Health Pill & Lockout Banner (`GET /api/yoto/auth-status`)
If StoryDeck Core's Yoto OAuth refresh token expires, is revoked (`invalid_grant`), or is unconfigured:
- The header status pill turns amber/red (`⚠️ Yoto Disconnected`).
- Interactive Player, Cards, and Playlists controls are cleanly replaced by the **`#yotoAuthBlockedView`** lockout panel alerting the household that Yoto cloud access needs attention.
- **Recovery:** Open `http://<core-server-ip>:5055/admin#settings`, expand **Yoto Play Cloud**, click **Connect Yoto (OAuth)** to re-authorize, and refresh `/`.

---

## 📱 2. Navigation, Core Status & The 4-Section Interface

### Collapsible Left Sidebar & Core Offline Awareness
- **Collapsible Sidebar:** Use the left sidebar (collapsible to icon-only mode on desktop or slide-over drawer on mobile) to switch between **Player**, **Library**, **Cards**, and **Playlists**, or jump directly to the **Admin Console (`/admin`)**.
- **Core Status & Offline Banner:** The sidebar footer displays a consolidated **`Core vX.Y.Z`** status indicator. If StoryDeck Core goes offline or becomes unreachable, a top offline banner appears automatically until connection is restored.

### Tab 1: Player (`🎛️`)
Remote control and telemetry for every physical Yoto player linked to your household:
- **Profile Avatar Carousel & Target Yoto Player (`#portalContextBar`):** Quickly switch child profiles using the visual **Profile Avatar Carousel** (highlighted active tile without redundant top-right profile badge) paired directly beside the **Target Yoto Player** selector (`Target Yoto Player` header aligned above separated `Online`/`Offline` and `Default` badges, with `🟢` / `🔴` status indicators in the player dropdown).
- **Now Playing Console & Live MQTT Confirmation Overlay (`#playerPendingOverlay`):**
  - Displays book/card cover art, active track/chapter title, playback source badge (`💿 Retail Card`, `⚡ Streaming`, `💾 Offline`), and live track progress (including a live **`☁️ Offline Upload: X/Y (Z% · status)`** telemetry pill whenever an offline transcode is running in the background).
  - **Non-Optimistic Playback Confirmation:** When you dispatch a play request, a translucent spinner overlay (**`⏳ Waiting for Yoto Player confirmation...`**) appears over the cover art until the Yoto Player confirms active playback via MQTT (or HTTP stream bytes begin flowing), preventing optimistic false-playing states (and guarding against 0-duration phantom MQTT states when a 3-digit `001` vs 2-digit `01` chapter key is resolved).
- **Full Transport, Scrubbing & Capped Volume Bar:** Play/Pause, Next/Previous chapter, **`-30s` / `+30s`** skip buttons, interactive scrub bar seeking, live playback speed selector (`0.75x`–`2.0x`), and a full `0–100%` volume slider displaying the Yoto App day/night ceiling marker (preventing volume from exceeding the parent cap).
- **Bedtime Sleep Timer:** One-tap `15m`, `30m`, `45m`, `60m`, or `Off` sleep timers dispatched directly to the player.
- **Continue Listening Shelf:** Displays the active child profile's recently played books with 1-click **`▶️ Resume`** buttons.

### Tab 2: Library (`📚`)
Browse your household's unified **Audiobookshelf + Yoto (Retail & MYO)** catalog scoped to each child (matching the Tablet Kiosk catalog):
- **Profile Scope Picker:** Filter by child profile, or choose **`[ 📚 All Household Library ]`** (`__all__`, available to authenticated `member`/`admin` users) for unrestricted household browsing across all ABS books and Yoto cards.
- **Source, Series & Sort Filtering:** Filter by content source (`All Sources`, `🎧 Audiobookshelf`, `💿 Yoto Cards & MYO`), the unified **Series / Groups** dropdown (matching the Admin Console's normalized multi-series grouping and `Exclude Single-Card Series` setting), **Sort** order (**`🔤 Sort: Name (A–Z)`** ignoring leading `A`/`An`/`The`, or **`📚 Sort: Series Order`** for numeric `#1, #2, #10` ordering within a series or grouped series-by-series across the full library), or instant text search across titles and authors. Each card displays a `🎧 ABS`, `💿 Yoto`, or `💳 MYO` badge (StoryDeck-created 5-character `yoto_card_id` playlists and eBook-only EPUB/PDF items are automatically excluded so only valid audio items appear without duplicate MYO entries).
- **Book Detail Modal (`GET /api/library/book/<item_id>/details`):**
  - **Last-Played Track Isolation & Chapter Suggestion:** Queries the signed-in user's (or active profile's) saved Audiobookshelf progress (`currentTime`, `isFinished`), isolates the exact chapter/track spanning `currentTime`, pre-selects that chapter in the **Start Chapter / Track** dropdown (`— ★ Last Played / Resume` with a **`🔖 Resume Track <N> @ <mm:ss> (<abs_username>)`** badge, or `— ★ Start Here (New)` / **`✨ New — Starting at Track 1`** if unplayed), and updates dynamically when toggling **`🎧 Play using my ABS account`**.
  - **Delivery Mode, Series Chaining & Series Start Point:** Choose `⚙️ Profile Default`, `⚡ Streaming`, `⏱️ Offline — Next 5 Hours (Rolling Window)`, `💾 Offline — Whole Book (<= 99 Tracks)`, or `📚 Offline — Whole Series (<= 100 Tracks)`, and optionally check **`📚 Follow entire series in order on this card`** (`group_kind: "series"`). Whenever series chaining or **Offline — Whole Series** is active, a **Series Start Point** selector lets you choose between **`📖 Start from this book`**, **`🔖 Resume active unfinished book in series`**, or **`⏮️ Start from Book 1 (beginning of series)`**.
  - **Targeted Player Action Button:** Displays the active player's name directly on the primary button (**`▶️ Play Now on <Player Name>`**) alongside **`💳 Assign to Specific Card Slot...`** (`POST /api/cards/assign`).

### Tab 3: Cards (`💳`)
Manage physical Make-Your-Own (MYO) cards and virtual slots stored in `bridge_slots`:
- **Profile & Personal Dedicated Cards (`profile_<id>` & `user_<user_id>`):**
  - **Multi-Playlist Mode (Default & Offline Retention):** When an offline book is assigned to a child profile, StoryDeck Core assigns or preserves a distinct 5-character `yoto_card_id` playlist on Yoto Cloud. When the child switches to another book via the Tablet Kiosk or Parent Portal, the previous book is archived into `cache_<profile>_<abs_item_id>` while permanently retaining its distinct playlist ID. Because the physical Yoto Player correlates cached audio by `cardId`, its internal 16GB–32GB flash memory retains the downloaded audio for all recently played books without requiring Wi-Fi re-downloads when switching back and forth.
  - **Magic Profile Cards (`primary_card_id`):** For families with a single physical Make-Your-Own card dedicated to a child, binding an explicit `primary_card_id` in Admin → Profiles configures a "magic daily driver" card. StoryDeck overwrites that single playlist ID in place via `POST /content` in <1s using cached track SHA-256 blocks (requiring no Yoto app relinking), but note that the physical player will invalidate its local cache for that card and requires a quick Wi-Fi check-in to refresh audio before traveling offline.
  - **Personal User Cards (`user_<user_id>`, `kind = "user_primary"`):** Signed-in household users playing with their personal ABS account (`use_user_abs` / `All Books` view) automatically get their own dedicated personal card (`<Name>'s Card`) rather than overwriting any child profile card, complete with persistent `yoto_card_id` reuse and `cache_user_<uid>_<book>` warm SHA caching.
  - **Unauthenticated LAN Guest Streaming (`guest_stream`):** Unregistered LAN Guests (`is_lan_guest: true`) never create user accounts or permanent card slots; their playback uses a single ephemeral `guest_stream` streaming playlist hidden from the Cards inventory.
- **Fleet / Multi-Use Cards (`permanent_myo`):** Assign either Audiobookshelf audiobooks/series or official Yoto retail/cloud cards (`yoto_card_id` via `GET /api/library/yoto`) to shared physical MYO cards.
- **Live Physical MYO Card Pairing & Re-Pairing (`🔗 Pair Physical Card` / `🔄 Re-Pair`):**
  1. Click **🔗 Pair Physical Card** (`GET /api/cards/detect`) and insert your physical Make-Your-Own card into any online Yoto Player.
  2. StoryDeck Core detects the inserted card in real time over MQTT and classifies it as an **Editable MYO Card** (`/content/mine`, `userId != "yoto"`, or the factory blank **"Make Your Own" guide story `hMkni`**) vs. a **Locked Retail Card** (`userId == "yoto"`).
  3. Choose whether to pair the card as a **Profile Primary Card** or a **Fleet / Multi-Use MYO Card** (`POST /api/cards/pair`). Paired custom Yoto MYO playlists default to **`💾 Offline`** mode automatically (unless a live streaming podcast/radio URL is detected).
- **Permanent Card Nickname, Editable Card ID & Timestamps (`✏️ Edit`):**
  - Every card row displays its unique **StoryDeck Card ID** badge, delivery mode badge (`⚡ Streaming`, `⏱️ Offline (5h Window)`, `💾 Offline (Book)`, `📚 Offline (Series)`, or `💿 Official Yoto`), series badge (`📚 <Series>`), and **Last Updated** timestamp.
  - Click **✏️ Edit** on any card to set a permanent **Card Nickname** (Schema v14 `bridge_slots.nickname`, e.g., *"Blue Roadtrip Card"* or *"Bedtime Card"*) that persists even when the assigned audiobook changes, move a card between **Profile Primary** and **Fleet**, override **Offline Series Layout** (`Use Global Default`, `Maintain Chapters`, or `Condense Chapters into Parts`), or manually edit/re-pair the Card ID.
- **Per-Card Controls & Offline Transfer Management:** Adjust card playback speed (`0.5x–2.0x` via `POST /api/cards/<slot_id>/speed`), toggle **Own Place** (`POST /api/cards/<slot_id>/own-place` — isolates progress locally in `bridge_slots.local_progress`), switch delivery mode directly between `⚡ Stream`, `⏱️ 5h Offline Window`, `💾 Whole Book Offline`, and `📚 Series Offline` (`POST /api/cards/<slot_id>/mode`), watch live auto-refreshing (3.5s poll) offline transcode progress bars displaying the active track number and title (`⏳ encoding (5/72 tracks) — Track 6: Tyrion`), control active builds inline with **⏸️ Pause**, **⏹️ Stop**, **▶️ Start / Resume**, and **✖️ Cancel** (`POST /api/cards/<slot_id>/transfer` — plus automatic cancellation if you reassign the card or switch modes mid-build), inspect persisted error callouts with 1-click **🔄 Retry** (`POST /api/cards/<slot_id>/retry`), or toggle **`📌 Pin`** (`is_pinned` / `is_protected`) to protect favorite cards from automated LRU cache eviction.

> [!IMPORTANT]
> **Physical MYO Card Linking Nuances & Yoto App Relinking:**
> 1. **Card Must Have a Custom Playlist or Factory "Make Your Own" Story:** A brand-new or erased physical MYO card **must** have either a custom playlist or the default Yoto **"Make Your Own" story (`hMkni`)** on it so the Yoto Player emits a valid MQTT `cardId` when inserted. Completely uninitialized blank NFC tags without a Yoto playlist pointer cannot be detected by the Yoto Player.
> 2. **Relinking via the Official Yoto App Requires Re-Pairing in StoryDeck:** When you link a physical MYO card to a different playlist inside the official **Yoto mobile app**, the Yoto app writes a **new `cardId` pointer** to the physical card's NFC chip.
>    - If the new `cardId` is already tracked in StoryDeck, inserting the card automatically refreshes its title and metadata (`YotoMqttBridge._sync_inserted_card_slot()`).
>    - If the Yoto app assigned a different `cardId` than the one saved on your StoryDeck slot, you **must click `🔄 Re-Pair`** on that card row (or **`🔗 Pair Physical Card`**) in **Portal → Cards** while the card is inserted in the player so StoryDeck discovers and binds the new `cardId` again.

### Tab 4: Playlists (`☁️`)
Direct visibility into all virtual playlists on your Yoto Cloud account (`/content/mine`):
- **Filter Chips:** Quickly view **All**, **StoryDeck Caches**, **Custom / External** (paired non-ABS Yoto MYO playlists remain cleanly classified as `Custom / External`), or **Pinned** manifests, with accurate chapter/track counts resolved across multi-track and single-chapter items.
- **Pin Protection & Cleanup:** Toggle `📌 Pin` on any Yoto Cloud playlist (`POST /api/yoto/playlists/<card_id>/pin`, matching by `yoto_card_id` or `abs_item_id`) to exclude it from automated eviction, manually delete old playlists (`DELETE /api/yoto/playlists/<card_id>`), or trigger **Prune StoryDeck Caches** (`POST /api/yoto/playlists/prune`) to reclaim cloud slots immediately.

---

## 🔗 Related Guides
- **[Web Admin Portal User Guide](Admin-Portal-User-Guide)**: Managing child profiles, curation matrix permissions, manual Yoto series overrides, and OTA updates.
- **[Audio Streaming & Offline Playback](Audio-Streaming-&-Offline-Playback)**: Technical deep dive into HTTP 206 MP3 streaming, silence snapping, native MQTT, and series-aware LRU pruning.
