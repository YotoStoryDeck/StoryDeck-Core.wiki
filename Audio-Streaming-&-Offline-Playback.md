# Audio Streaming, Embedded MQTT & Offline Playback Engine

**StoryDeck Core** embeds the full Audiobookshelf-to-Yoto streaming, offline upload, silence-detection, and Yoto Cloud MQTT engine directly inside `core/bridge/` and `core/player_service.py`—running everything natively inside one container.

---

## 🎙️ 1. On-the-Fly `ffmpeg` HTTP 206 Streaming, Tap-Time Resume & Pre-Encoded Warm Starts (`core/bridge/streamer.py`, `core/bridge/playback.py`, `core/bridge/playback_sync.py`)

Physical Yoto Players cannot natively decode M4B, OPUS, FLAC, or OGG files and support at most **100 tracks** per card. StoryDeck Core solves this with zero permanent host audio caching:

1. **Dynamic Transcoding (`/s/audio/<slot_id>/<track_idx>`):**
   - Streams `64 kbps` mono `44.1 kHz` constant-bitrate (CBR) MP3 audio directly from Audiobookshelf source files using `ffmpeg` (supporting both `GET` and `HEAD` probes).
   - Full **HTTP `206 Partial Content`** byte-range support enables chapter seeking and playback resumption with minimal memory footprint.
2. **Real-Time Speed Scaling (`atempo`):**
   - Per-card or player speed multipliers (`0.5x`–`2.0x`) are applied live via `ffmpeg`'s `atempo` audio filter while preserving natural vocal pitch.
3. **Tap-Time ABS Resume, Pause-Without-`Range` Resume & Silence + MQTT Chapter Auto-Jump (`PlaybackManager.resolve_track_request()`):**
   - **Pause/Resume Without `Range` Header:** When a Yoto Player is paused, it hangs up its HTTP connection and later reconnects at byte `0` without a `Range` header. `resolve_track_request()` detects the active session on that slot/track and resumes from `pause_pos - pause_rewind` (`2s` rewind for pauses `< 30s`; `15s` rewind for pauses `>= 30s`).
   - **Fresh Tap on Active Chapter:** On a fresh card tap, if the listener's saved Audiobookshelf (or `own_place` local) position (`currentTime - 15s`) falls inside the requested track, the stream starts directly from that offset (`override_start_sec`).
   - **Fresh Tap on Wrong Chapter (Silence + MQTT Auto-Jump):** If the Yoto Player asks for Track 1 (or a remembered older track) while the listener's saved ABS position is in another chapter (e.g., Chapter 8), `/s/audio/<slot_id>/<track_idx>` serves `2.5s` of uncached silent MP3 (`generate_silence()`, `Cache-Control: no-store`) and dispatches an asynchronous MQTT `play(device_id, card_id, track=8)` command (`trigger_mqtt_track_jump()`) so the player automatically switches to the right chapter and resumes.
   - **Explicit Chapter Selection (`mark_exact_next`):** Starting a specific chapter `> 1` from the Web Portal or Tablet Kiosk calls `mark_exact_next(slot_id)` so the chosen chapter starts cleanly at its beginning without rewinding or auto-jumping back to the old position.
4. **99-Track Sliding Window (`window_start`, step `90`) & Multi-Book Series Chaining (`core/bridge/chapters.py`, `core/bridge/series.py`):**
   - Books with more than 99 chapters automatically expose a 99-track sliding window (`window_start(index, total)` moving in steps of `90` with a 9-track overlap) centered on the listener's current progress.
   - Cards assigned with `group_kind: "series"` (`📚 Follow entire series in order on this card`) chain subsequent books in the series up to 99 tracks (`make_layout()`) and automatically mark completed books finished and advance `slot.abs_item_id` when playback crosses into the next book.
5. **Pre-Encoded Warm Starts (`WarmBuffer` / `preencode_warm_start`):**
   - Whenever a streaming session finishes (`finish_session()`), `schedule_warm_start()` pre-encodes the first 5 seconds of MP3 audio at the new resume position in the background. On the next card tap, `/s/audio/<slot_id>/<track_idx>` yields `warm_bytes` immediately before spawning `ffmpeg` for the remainder of the chapter.

> [!NOTE]
> **Playback Resumption & Chapter Seeking:** When paused, physical Yoto Players reconnect from byte 0 without a `Range` header, and cannot seek inside an HTTP stream on initial card tap. StoryDeck Core transparently manages pause rewind offsets, intra-chapter start offsets, and silent MP3 auto-jumps via MQTT so playback always resumes seamlessly at the listener's exact position.

---

## ✂️ 2. Quiet-Cut Silence Snapping (`core/bridge/quiet.py`)

Long audiobooks or multi-hour parts must be split cleanly into track segments. Blindly splitting at exact 30-minute timestamps cuts speakers off mid-sentence.

`QuietSpots` (`core/bridge/quiet.py`) prevents jarring cuts:
1. When assigning a book in `BridgeManager.assign_abs_book_to_slot()`, `chapter_spans()` receives `snap=quiet_spots.snapper(abs_item_id)`.
2. For un-scanned part boundaries, `QuietSpots.scan_windows()` triggers background `ffmpeg -af silencedetect=noise=-30dB:d=0.5` scans around target split points.
3. Detected speech pauses are persisted so subsequent track spans snap cleanly to natural silence between sentences.

```mermaid
flowchart LR
    subgraph AudioStream["Audio Stream Segment"]
        direction LR
        A["... spoken words ..."] --> B["Target Split Time (mid-sentence)"] --> C["Quiet Pause (silence >= 0.5s)"] --> D["... next sentence ..."]
    end

    Target["Naive Cut Point<br/>(Mid-Sentence Cut)"] -.->|"Bypassed"| B
    Actual["Snapped Cut Point<br/>(Clean Silence Boundary)"] ==>|"Aligned"| C
```

---

## 📡 3. Native Embedded Yoto MQTT & Bi-Directional ABS Progress Sync

When Yoto Cloud OAuth credentials are configured:
- **`YotoMqttBridge` (`core/bridge/mqtt_client.py`):** Maintains persistent Yoto Cloud MQTT subscriptions (`yoto_api.mqtt.client.YotoMqttClient`, imported lazily when active) for real-time `EventPatch` (`cardId`, `position`, `trackLength`, `playbackStatus`, `chapterKey`, `trackKey`), `StatusPatch` (battery %, charging, day/night mode, `volume_max`), and `PresenceEvent` updates. Inspect live health via `GET /api/bridge/mqtt/status`.
- **`PlaybackManager` (`core/bridge/playback.py`):** Tracks active `/s/audio/<slot_id>/<track_idx>` byte-range sessions per player, converts elapsed bytes into exact book seconds, and periodically syncs `currentTime` and `timeListened` back to the assigned listener's (or personal adult `use_user_abs`) Audiobookshelf user account during playback and on stream close.
- **Offline Card MQTT Position Sync & Auto-Jump (`OfflineTranscodeManager.on_mqtt_event()`):** When a Yoto Player plays an offline card (`yoto:#<sha256>`), `PlaybackManager.on_mqtt_event()` forwards the telemetry to `OfflineTranscodeManager.on_mqtt_event()`, which maps `(track_idx, position * speed)` back to exact book timestamps, writes progress to Audiobookshelf (or `own_place` local store) every 15 seconds and on pause/stop, guards against overwriting newer phone progress (`lastUpdate`), marks earlier books finished when crossing book boundaries on multi-book offline cards, and auto-jumps whole-book offline copies from Track 1 to the listener's saved ABS resume track/offset on first play.

> [!NOTE]
> **Keep Own Place (`📍 Own Place`):** Enabling **Keep Own Place** on a card in the Web Portal stores that card's listening progress exclusively inside StoryDeck (for both streaming and offline playback) and **does not update Audiobookshelf at all**—even if the Listener Profile has its own linked Audiobookshelf account. Leave **Keep Own Place** turned **off** (default) if you want progress to sync to the profile's linked Audiobookshelf account; turn it **on** when you want an independent bookmark (for example, re-listening to a favorite book without changing your Audiobookshelf progress, or sharing one Audiobookshelf account across multiple listeners).

---

## 💾 4. Offline Card Copies, Multi-Playlist Hardware Flash Retention & Series-Aware LRU Pruning (`core/bridge/offline*.py`)

In addition to live Wi-Fi streaming, StoryDeck Core transcodes books on demand into MP3 tracks and uploads them directly to your Yoto Cloud account so physical Yoto Players download them to internal flash memory (16GB–32GB) for car trips, flights, and outdoor listening without Wi-Fi.

```mermaid
flowchart TD
    subgraph ABS["Audiobookshelf Server"]
        B1["Book A (Ch. 1-10)"]
        B2["Book B (Ch. 1-8)"]
        B3["Book C (Ch. 1-15)"]
    end

    subgraph StoryDeck["StoryDeck Core (Orchestrator)"]
        SlotA["Profile Slot A (Active Book)"]
        SlotB["Cache Slot B (Retained Book)"]
        SlotC["Cache Slot C (Retained Book)"]
        Pruner["LRU Cache Pruner (Atomic Series Awareness)"]
    end

    subgraph YotoCloud["Yoto Cloud (CAS Architecture)"]
        YP1["Playlist 1 (ID: AbCdE)"]
        YP2["Playlist 2 (ID: XyZ12)"]
        YP3["Playlist 3 (ID: K9LmN)"]
        CAS[("Content-Addressed Audio Storage (S3)<br/>Keyed by Track SHA-256 (Zero Audio Duplication)")]
    end

    subgraph YotoPlayer["Physical Yoto Player (16GB–32GB Internal Flash)"]
        F1["Cached Audio: AbCdE ✅"]
        F2["Cached Audio: XyZ12 ✅"]
        F3["Cached Audio: K9LmN ✅"]
    end

    B1 --> SlotA --> YP1 --> F1
    B2 --> SlotB --> YP2 --> F2
    B3 --> SlotC --> YP3 --> F3
    YP1 & YP2 & YP3 -.->|Reference SHA-256| CAS
    Pruner -.->|Evicts oldest when >8 books| YotoCloud
```

> [!TIP]
> **Hardware Flash Caching & Offline Retention:** Yoto Player hardware indexes downloaded audio tracks by `cardId`. Overwriting a single reused playlist ID purges the player's local flash cache for that card, forcing Wi-Fi re-downloads when switching between books. To ensure true offline retention for recently played ABS content, StoryDeck Core maintains distinct Yoto Cloud playlists per retained book up to the profile's `offline_retention_limit`, utilizing Content-Addressed Storage (CAS) so audio is never duplicated on Yoto S3 while the player's internal flash cache remains 100% warm.

### 4.1 Dual-Layer Storage & Deduplication Mechanics
* **Zero Audio Duplication (Content-Addressed Storage):** When audio files are transcoded and uploaded to Yoto Cloud, each track is stored by its SHA-256 hash (`yoto:#<sha256>`). If Book A is listened to by multiple profiles, or re-accessed after months, StoryDeck never re-transcodes or re-uploads audio bytes. Yoto Cloud's S3 stores exactly one copy of each audio block.
* **Per-Profile Playlist Isolation:** Even though audio is shared, each profile maintains its own playlist IDs in Yoto Cloud. This isolates playback progress and bookmarks so listener reading the same title do not overwrite each other's reading position.
* **Automated LRU Cache Pruner (`prune_evicted_profile_playlists()`):** Enforces `offline_retention_limit` (default: 8 books per profile). When a listener starts a 9th book, the pruner deletes the oldest evicted playlist from Yoto Cloud while protecting active whole series atomically.

### 4.2 Playback & MYO Card Workflows

| Mode | Playback Trigger | Yoto Player Caching Behavior | Ideal Use Case |
| :--- | :--- | :--- | :--- |
| **Multi-Playlist Fleet (Default)** | Touch Controller, Tablet Kiosk, or Web Portal | **100% Flash Retained.** Plays instantly from hardware flash storage without downloading. | Daily home listening, offline travel, road trips, car rides. |
| **Dedicated MYO Cards** | Physical plastic card inserted into Yoto Player | **100% Flash Retained.** Linked once via the official Yoto app to the book's Yoto Cloud playlist. | Listener's favorite books or whole series kept on dedicated cards. |
| **Magic Profile Card (`primary_card_id`)** | Single plastic card inserted into Yoto Player | **Dynamic In-Place Overwrite.** Repointed using cached SHA-256 hashes in <1s. Requires 1 Wi-Fi sync after swapping before traveling offline. | Families with limited blank MYO cards wanting 1 "daily driver" card. |

### 4.3 Offline Sub-Modes & Packing Engine
1. **Three Offline Sub-Modes (`bridge_slots.offline_mode`):**
   - **`⏱️ Offline — Next 5 Hours (`offline_next` / `submode: "next"`):**
     - **Whole-Book Shortcut for $\le 5\text{h}$ Media:** If the total audiobook (or remaining series chain) is $\le 5$ hours, the entire book is loaded from `0:00` so every chapter from the very beginning is on the card.
     - **1.5-Hour Chapter-Snapped Lookback for $> 5\text{h}$ Media:** When the audiobook is longer than 5 hours, the planner steps back **1.5 hours prior to the current ABS resume point** (`resume_start - 1.5h`), snaps backward to the **beginning of the chapter/track containing that timestamp** (`DEFAULT_LOOKBACK_HOURS = 1.5`), and packs a 5-hour window forward from that chapter boundary (rolling into subsequent series books if needed). That keeps $\ge 1.5$ hours of earlier chapters on the card for rewinding the next morning after a bedtime sleep timer while still leaving $2\text{–}3.5$ hours of forward audio before the window needs refreshing. On first play, `on_mqtt_event()` automatically jumps from Track 1 to the active resume track/offset while allowing the listener to twist the left knob backward into any of the lookback tracks.
   - **`💾 Offline — Whole Book (`offline_book` / `submode: "book"`):** Uses binary-search track packing (`plan_whole`, `chapter_units`, `min_tracks`) to pack an entire audiobook into $\le 99$ tracks ($\le 7000\text{s}$ each).
   - **`📚 Offline — Whole Series (`offline_series` / `submode: "series"`):** Supports configurable packing via **Admin → Settings → Preferences → Offline Series Card Layout** (global `offline_series_packing`) or per-card overrides in **Portal → Cards → Edit** (`bridge_slots.series_packing`):
     - **`Maintain Chapters — Rolling Whole Books (<= 100 Tracks, Default)` (`chapters`):** Keeps every book's original chapters intact and packs as many whole books as fit up to 100 tracks (never splitting/condensing chapters unless a single book alone exceeds 100 chapters). When a leading book finishes (on Yoto MQTT playback or scheduled ABS progress sync), `refresh_offline_series_slots()` automatically drops the completed book and rolls the next book(s) onto the card while reusing cached `yoto_sha256` track hashes for books still present.
     - **`Condense Chapters into Parts` (`condense`):** Merges neighboring chapters via `plan_whole()` into longer tracks up to 100 total tracks to fit maximum books on a single card.
     - **Series Start Point (`series_start`):** Choose `Start from this book` (`selected`), `Resume active unfinished book` (`active`), or `Start from Book 1` (`beginning`) in the book modal when assigning a series.
2. **Immediate Streaming & Live Hybrid Mixed Playlists (`save_mixed_playlist`):**
   - If an unpaired slot is assigned in an offline mode before it has a 5-character alphanumeric Yoto `cardId`, StoryDeck immediately creates an initial 5-char streaming playlist on Yoto Cloud so playback can begin right away.
   - While background transcoding and upload are running, `OfflineTranscodeManager` publishes a hybrid playlist (`YotoPlaylistMixin.save_mixed_playlist()`) every `LIVE_BATCH = 5` finished tracks or `120s` (skipping updates while the card is actively playing on a Yoto Player) where completed tracks use `yoto:#<sha256>` offline audio and remaining tracks stream from `/s/audio/<slot_id>/<track_idx>`.
3. **Yoto Cloud Cover, Custom Split-Track Icons & 16×16 Display Icon Upload (`core/bridge/icons.py`):**
   - Uploads book cover art to Yoto's CDN (`POST /media/coverImage/user/me/upload` via `upload_abs_cover_to_yoto()`) and uploads custom or procedural 16×16 chapter icons (`POST /media/displayIcons/user/me/upload` → `yoto:#<mediaId>`, deduplicated in `_UPLOADED_ICON_CACHE` by PNG content digest) so covers and chapter icons display even when the player is away from home Wi-Fi.
   - For split chapters and multi-book tracks (`offline_sync.py` / `bridge_stream.py`), `resolve_source_chapter_idx()` maps each transcoded track's midpoint back to its source Audiobookshelf `chapter_idx` so custom per-chapter pixel art is preserved instead of falling back to the book cover.

   > [!NOTE]
   > Custom chapter artwork stays intact even when long chapters are subdivided or multiple books are chained into a series, because each track maps back to its original Audiobookshelf chapter midpoint.

4. **Dedicated Multi-Playlist Preservation & In-Place Magic Card Support (`BridgeManager.update_profile_primary_card()`):**
   - **Multi-Playlist Mode (Default):** Offline slots assigned to profiles without an explicit physical card keep distinct Yoto Cloud playlist IDs. When switching books, `BridgeManager` archives the old book into `cache_<profile>_<abs_item_id>` while permanently preserving its distinct `yoto_card_id` on Yoto Cloud. The physical Yoto Player's hardware flash cache remains 100% warm for all cached books.
   - **Magic Profile Card (`primary_card_id`):** If a physical plastic card is explicitly bound to a profile (`primary_card_id`), StoryDeck preserves that single 5-character `yoto_card_id` and overwrites its tracks in place via `POST /content` in <1s using pre-uploaded `yoto_sha256` hashes, requiring no re-linking in the Yoto app.
5. **Transfer Lifecycle Controls (`Pause`, `Stop`, `Start/Resume`, `Cancel`, `Retry`), Auto-Superseding & Startup Verification:**
   - **Inline Controls (`POST /api/cards/<slot_id>/transfer` & `/retry`):** Active offline builds expose **⏸️ Pause** (flushes newly uploaded tracks to Yoto Cloud and frees the build queue for other cards), **⏹️ Stop** (halts encoding while preserving uploaded track hashes), **▶️ Start / Resume**, **✖️ Cancel** (aborts the active build and resets status cleanly), and **🔄 Retry** (on persisted failures). Reassigning a card, switching delivery modes, or deleting a slot automatically cancels/supersedes any older in-flight offline build.
   - **Startup Recovery & Integrity Checks:** On server startup (`start_bridge_services()`), `OfflineTranscodeManager.resume_interrupted_jobs()` scans `bridge_slots` for offline slots interrupted mid-upload (`offline_status == 'building'`, skipping `paused`, `stopped`, and `failed` slots) and automatically resumes encoding from the last verified track.
   - **Pre-Upload Byte Size & Post-Transcode Duration Checks:** Before saving any track's `yoto_sha256`, StoryDeck verifies that the encoded MP3 buffer is at least `85%` of the expected CBR 64 kbps byte length (`streamer.seconds_to_bytes()`) and that Yoto Cloud's transcoded duration matches `(end_time - start_time) / speed` within `10%` / `15s`.
   - **Boundary Track Cross-Check on Startup:** Before resuming an interrupted job, `_verify_last_uploaded_track()` cross-checks the last recorded `yoto_sha256` track against the live Yoto Cloud playlist (`get_card_detail(yoto_card_id)`). If the boundary track was not yet committed to the live playlist or fails duration/fileSize validation, its `yoto_sha256` is cleared in SQLite so the boundary track is cleanly re-encoded and re-uploaded from scratch.
6. **Atomic Whole-Series Retention (`prune_evicted_profile_playlists()`):**
   - Runs automatically at the end of `perform_library_refresh()` (`core/scheduler.py`) and manually via `POST /api/yoto/playlists/prune`:
     - Keeps pinned slots (`is_pinned = 1` / `is_protected = 1`) indefinitely.
     - Evaluates the profile's top `offline_retention_limit` recent ephemeral slots (`kind IN ('profile_cache', 'ephemeral_offline')`) and **retains all sister books belonging to the same series**, pruning older unpinned caches cleanly from Yoto Cloud and SQLite.

> [!NOTE]
> **Yoto Cloud Identifier Standards:** Custom Yoto Cloud playlists strictly require 5-character alphanumeric card identifiers (`cardId`). StoryDeck Core automatically generates and manages these identifiers when synchronizing playlists.
>
> **Audiobookshelf Metadata Expansion:** StoryDeck Core automatically requests expanded track listings from Audiobookshelf (`expanded=1`) to resolve complete chapter boundaries and audio stream URLs.

---

## 🧭 5. Audible/Audnexus Chapter Finder & Old MYO Card-to-ABS Viterbi Transfer (`core/bridge/chapter_finder.py`, `core/bridge/transfer.py`)

StoryDeck Core includes two built-in library migration and repair engines:
1. **Audible / Audnexus Chapter Finder (`core/bridge/chapter_finder.py`):**
   - Queries Audible's catalog API and `api.audnexus.us/books/<ASIN>/chapters` (`GET /api/bridge/chapters/lookup/<item_id>`), automatically strips Audible intro/outro branding offsets when doing so better matches the ABS audio file duration, evaluates match quality (`good`, `check`, `bad`), and applies the repaired chapter markers directly to Audiobookshelf (`POST /api/bridge/chapters/apply/<item_id>`).
2. **Old MYO Card-to-ABS Viterbi Position Transfer (`core/bridge/transfer.py`):**
   - Uses Viterbi dynamic programming (`match_tracks_to_books()`) to align track durations and keywords on a hand-uploaded Yoto MYO playlist against candidate Audiobookshelf books (`GET /api/bridge/transfer/analyse/<card_id>`), correlates the Yoto Player's live MQTT track and position on that card, and writes the listener's exact book position into Audiobookshelf (`POST /api/bridge/transfer/apply/<card_id>`).

---

## 🔒 Yoto Hardware & Cloud Limits
- **100-Track Playlist Ceiling:** Yoto Cloud playlists allow up to 100 tracks per card (`ffmpeg` chapter merging keeps books inside limits).
- **Cloud Dependency for Initialization:** Physical Yoto players query Yoto Cloud on card tap to fetch stream URLs unless already cached offline on the player's internal storage.
- **Roaming HTTPS Requirement:** Playing streamed cards outside home Wi-Fi requires HTTPS publishing of `/s/*` via **[Reverse Proxy & SSL Publishing](Reverse-Proxy-&-SSL-Publishing)**.
