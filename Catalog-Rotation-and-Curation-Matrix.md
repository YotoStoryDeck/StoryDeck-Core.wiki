# Catalog Rotation Engine & Curation Matrix Specification

This document provides the definitive architectural specification for the **StoryDeck Curation Matrix**, the **Deterministic Daily Discovery Rotation Engine**, and the exact **Order of Operations** that governs how audiobooks, podcasts, and Yoto cards are selected, weighted, clustered, and displayed on bedside StoryDeck Touch controllers and Tablet Kiosks.

---

## 🏛️ 1. Profile vs. Device Settings

In **StoryDeck Core**, Listener Profiles and hardware displays have a strict separation of responsibilities:

```mermaid
flowchart TD
    ProfileConfig["Listener Profile Settings<br/>(Curation, Daily Rotation, Hide Physical)"] --> ServerEngine["StoryDeck Core Curation Engine"]
    ServerEngine -->|"Curated Catalog"| TouchClient["Bedside Touch Display / Tablet Kiosk"]
    HardwareConfig["Hardware Display Settings<br/>(Speaker Lock, Settings PIN, Sleep & Night Clock)"] -.->|"Hardware Behavior Only"| TouchClient
```

### Rule of Precedence
* **The Listener Profile always owns library curation and rotation.** When a bedside Touch display or Tablet Kiosk connects to StoryDeck Core, the server builds that profile's catalog (applying permissions, highlights, series grouping, and daily rotation) and sends the finished list to the screen.
* **Device settings never override a profile's library.** Settings configured on a display or under **Admin → Hardware Displays** govern physical hardware behavior only—such as locking playback to a specific bedroom speaker, setting the **Settings PIN**, screen sleep timeout, and night-clock hours. Any rotation or card-limit controls shown on an unassigned device act only as fallbacks until that display is assigned to a Listener Profile.

> [!NOTE]
> **Using a StoryDeck Touch in Standalone Mode?** Standalone Mode (connecting an ESP32 Touch display directly to Yoto Cloud without StoryDeck Core) uses on-device curation instead of Listener Profiles. See the StoryDeck Touch guide: **[Dual-Mode Operation: Core vs. Standalone](https://github.com/YotoStoryDeck/StoryDeck-Touch/wiki/Dual-Mode-Operation-Core-vs-Standalone)**.

---

## 📊 2. Technical Entity & Field Mapping

The following matrix maps every technical field, database column, API parameter, and UI element involved in the curation and rotation pipeline:

| Friendly Name | Technical ID / DB Column | Data Type | Storage Location | Scope / Authority | Description & Operational Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Permission State** | `permission` | `TEXT ('allowed' \| 'excluded')` | `profile_media_permissions` table | Profile | Explicit allow/exclude override paired with `is_highlight` & `inherit` rules. |
| **Pinned Highlight** | `is_highlight` | `BOOLEAN (0/1)` | `media_items` table / API | Global Media | Pins item to Tier 2 with a ⭐ badge; exempt from rotation drop. |
| **Physical Ownership**| `has_physical` | `BOOLEAN (0/1)` | `media_items` table | Global Media | Flags that a physical plastic card exists in the bedroom. |
| **Hide Physical Toggle**| `hide_physical`| `BOOLEAN (0/1)` | `profiles` table | Profile | When `true`, completely strips all `has_physical=1` items from the screen. |
| **Touch Catalog Limit** | `catalog_rotation_limit`| `INTEGER` | `profiles` table | Profile | Maximum items (default: 60) on ESP32 Touch. Lower inventory improves boot speed and eliminates scroll lag. |
| **Kiosk Catalog Limit** | `kiosk_catalog_limit` | `INTEGER` | `profiles` table | Profile | Maximum items on Tablet Kiosks (default: 0 = Unlimited full library; positive integer caps items). |
| **Rotation Rollover Hour**| `catalog_rotation_hour` | `INTEGER (0-23)` | `profiles` table | Profile | Wall-clock hour (default: 3 for 3:00 AM) when the daily discovery hash seed rolls over. |
| **Last Played Timestamp**| `last_played_at` | `DATETIME` | `media_playback_history` table | Profile | Real-time timestamp of last listen; pulls item into Tier 1 (Top 8). |
| **Manual Yoto Series** | `series`, `series_order` | `TEXT` | `media_series_overrides` table | Yoto Cards | Admin-curated series & decimal sequence override (`is_series_overridden=true`); survives upstream syncs. |
| **Auto Series / Multi-Series** | `series_list`, `series_order` | `JSON / TEXT` | `media_items.raw_metadata` | Global Media | Auto-extracted series memberships (joined with manual overrides in `get_catalog_matrix()`). |
| **Predetermined Cover**| `series_cover`, `series_cover_id` | `URL String` | Computed on Read | Catalog API | Direct URL of Book #1 cover art; eliminates client-side cover discovery. |
| **Player Lock** | `lock_player`, `locked_player_id` | `BOOLEAN / TEXT` | `esp32_devices` table | Hardware Device | Forces playback commands to target a specific bedroom Yoto speaker. |

---

## ⚙️ 3. The 6-Phase Order of Operations Pipeline

Whenever a bedside display or Tablet Kiosk loads a profile's catalog, StoryDeck Core processes the audio library through a six-phase pipeline:

```mermaid
flowchart TD
    Start["Phase 1: Ingest & Candidate Extraction\n(Master ABS Library & Yoto Cloud)"] --> MatrixGate{"Phase 2: Curation Matrix Gate\n(Per-Profile Permission Evaluation)"}
    
    MatrixGate -- "State: exclude" --> Drop1["⛔ Discard Immediately"]
    MatrixGate -- "State: inherit (Tag mismatch)" --> Drop1
    MatrixGate -- "State: allow / highlight / inherit (Tag match)" --> PhysGate{"Phase 3: Physical Suppression Gate\n(hide_physical == True?)"}

    PhysGate -- "has_physical == True" --> Drop2["⛔ Discard (Physical Owned)"]
    PhysGate -- "has_physical == False OR hide_physical == False" --> Tiering["Phase 4: Tier Partitioning\n(Recent vs Highlight vs Pool)"]

    Tiering --> T1["Tier 1: Recently Played\n• Top 8 reverse-chronological\n• Atomic whole-series expansion"]
    Tiering --> T2["Tier 2: Sticky Pinned Highlights\n• is_highlight = 1 (⭐ badges)\n• Alphabetical sort\n• Atomic whole-series expansion"]
    Tiering --> T3["Tier 3: Daily Discovery Pool\n• All remaining unpulled items"]

    T1 --> FinalArray["Final Microcontroller Catalog\n(Capped at catalog_rotation_limit)"]
    T2 --> FinalArray
    T3 --> Cluster["Phase 5: Atomic Whole-Series Clustering\n• Group books into series:{name} or card:{id}\n• Sort sequence #1 to #N"]

    Cluster --> HashEngine["Phase 6: Deterministic Seeded Hash & Weighting\n• Seed: sha256(profile_key : YYYY-MM-DD : rep_id)\n• Physical Weighting: rank = hash * 3\n• Digital Weighting: rank = hash * 1"]

    HashEngine --> FillCap["Fill Catalog Slots until Limit Reached"]
    FillCap --> FinalArray
```

---

### Phase 1: Ingest, Audio Validation & Deduplication (`ABSClient.is_valid_audio_item()`)
* Core extracts all synced audio items from the `media_items` table (Audiobookshelf audiobooks, commercial Yoto cards, and Make Your Own playlists).
* **Strict Audio-Only Gate (`ABSClient.is_valid_audio_item()`):** Only playable Audiobookshelf items with `not isMissing`, `not isInvalid`, `duration > 0.0`, and `numAudioFiles / numTracks > 0` are ingested or served. eBook-only entries (`EPUB`, `PDF`, `MOBI`, `AZW3`, `CBZ`, `CBR`, `TXT`) with zero audio files are strictly excluded.
* **StoryDeck-Generated Yoto Playlist Deduplication:** Any 5-character Yoto Cloud `cardId` linked to a StoryDeck `bridge_slots` ABS slot (`yoto_card_id`) is filtered out during both `YotoLibraryMixin.get_raw_library()` and `database.get_catalog_matrix()` so StoryDeck's own streaming/offline caches never appear as duplicate `💳 MYO` items in the catalog.
* Items are normalized: accented characters, smart quotes, and Unicode symbols are sanitized into display-safe ASCII (`sanitize_display_text`) to prevent microcontroller font corruption.

---

### Phase 2: Curation Matrix Evaluation (4-State Access Control)
Every candidate media item is evaluated against the active Listener Profile using the 4-state matrix:
1. **`exclude` (Highest Priority Suppression):**
   * If a book is explicitly marked **Exclude** for this listener, it is dropped immediately. Tag rules, favorites, and physical ownership cannot override an explicit exclusion.
2. **`highlight`:**
   * Explicitly grants access to the listener and sets `is_highlight = 1`. Marked with a ⭐ badge and prioritized for Tier 2.
3. **`allow`:**
   * Explicitly grants access to the listener, bypassing general tag restrictions. The item enters the candidate pool for rotation.
4. **`inherit` (Fallback State):**
   * Access is determined by inheritance:
     - For Audiobookshelf content: Checks if the item's library tags match the listener's allowed ABS tags (e.g. `Listeners`, `Bedtime`, `Toddler`).
     - For Yoto content: Checks global household rules (`include_all` for commercial cards, `include_myo_by_default` for playlists).

---

### Phase 3: Physical Suppression Gate (`hide_physical`)
* Admins who maintain physical cards in bedside binders or wooden displays often want the touchscreen dedicated exclusively to discovering digital-only content.
* If the active profile has `hide_physical: true`, any item with `has_physical: true` is dropped before tier allocation.

---

### Phase 4: Tier Partitioning (Recent vs. Highlights vs. Pool)
Surviving items are partitioned into three functional tiers:
* **Tier 1 — Recently Played (Sticky Top 8):**
  - Items with active playback history for this listener (`last_played_at`).
  - Sorted in descending reverse-chronological order (most recently heard first).
  - Capped at the 8 most recent titles. (Overflow recent items gracefully drop into Tier 3).
* **Tier 2 — Sticky Pinned Highlights:**
  - Items tagged `highlight` (or `is_highlight: true`) that have not been played recently.
  - Sorted alphabetically by title (ignoring leading articles like "The", "A", "An").
* **Tier 3 — Discovery Rotation Pool:**
  - All remaining unplayed, non-highlighted items eligible for daily rotation.

---

### Phase 5: Atomic Whole-Series Clustering & Expansion
> [!IMPORTANT]
> **The Broken Sequel Problem:** Standard rotation algorithms rotate books individually. In a multi-book series (e.g. *The Chronicles of Narnia* or *Magic Tree House*), individual rotation frequently leaves a listener with Book #4 and Book #7 on their display while Books #1, #2, and #3 are rotated out!

StoryDeck eliminates broken sequels through **Atomic Whole-Series Clustering**:
1. **Series Grouping:**
   - Every item is mapped by its primary `series` and secondary `series_list` tags.
   - Books belonging to the same series are clustered together and sorted by numerical sequence (`_book_seq_key`: `#1`, `#2`, `#3`...).
2. **Whole-Series Recursive Pull:**
   - When any book in Tier 1 (Recently Played) or Tier 2 (Pinned Highlights) is added to the final catalog, the engine **automatically pulls all sister books in that series into the catalog alongside it**.
   - If a listener listened to *Harry Potter #3*, Books #1, #2, #4, #5, #6, and #7 are atomically pulled into the catalog so the full series remains accessible.

---

### Phase 6: Deterministic Seeded Hash & Physical Down-Weighting
For all remaining unpulled items in Tier 3 (Discovery Pool):
1. **Cluster Representative:**
   - Standalone books form single-item clusters (`card:<id>`).
   - Series form whole-series clusters (`series:<name>`). The lowest-sequence unplayed book (typically Book #1) serves as the cluster's representative ID (`rep_id`).
2. **Deterministic Daily Seed:**
   - To provide stability throughout a listener's day while delivering fresh variety overnight, rotation is deterministic:
     $$\text{Seed} = \text{SHA256}(\text{profile\_key} : \text{YYYY-MM-DD} : \text{rep\_id})$$
   - The hash produces an integer rank from the first 8 hex characters:
     $$\text{Base Rank} = \text{int}(\text{hash}_{0..7}, 16)$$
3. **Physical Card Ownership Weighting ($3\times$ Multiplier):**
   - If a cluster consists of physically owned cards (`all_phys == True`), its rank is multiplied by 3:
     $$\text{Final Rank} = \text{Base Rank} \times 3$$
   - Because clusters are sorted in ascending order of rank (lowest rank wins), this $3\times$ penalty significantly deprioritizes physically owned books, allowing digital-only audiobooks to fill the daily quota while still providing occasional physical rediscoveries.
4. **Quota Fill & Predetermined Series Covers:**
   - Clusters are pulled in ascending rank order until the profile's `catalog_rotation_limit` is satisfied.
   - **Predetermined Series Covers:** On output, the engine automatically assigns Book #1's cover art to `series_cover` and `series_cover_id` for every card in the series, ensuring the Level 1 Series tab renders instant artwork without runtime lookups.

---

## 🛠️ 4. Technical Maintenance & Redundancy Notes

### Why Device-Level Rotation Settings in Core Are Deprecated
* In early prototypes before multi-listener profiles existed, rotation limits were stored at the hardware device level.
* When Listener Profiles and the Curation Matrix were engineered, rotation limits (`catalog_rotation_limit`) and refresh hours (`catalog_rotation_hour`) were moved to the **Listener Profile** (allowing a 4-year-old toddler to have a tight 40-card rotation refreshed at 3:00 AM, while an 8-year-old listener has a 120-card rotation refreshed at 6:00 AM).
* Any residual rotation inputs in device-level modals are purely fallback defaults; in all active operations, **the Profile configuration takes total precedence**.

---

## 🔗 5. Cross-References & Related Documentation

- **[Profiles & Curation](Profiles-and-Curation.md)**: Profile setup, ABS account linking, and listener tag assignments.
- **[Admin Portal User Guide](Admin-Portal-User-Guide.md)**: Step-by-step walkthrough of the Curation Matrix spreadsheet and batch operations.
- **[REST API Specification](REST-API-Specification.md)**: Reference for catalog refresh, profile settings, and series override endpoints.
- **[Dual-Mode Operation: Core vs Standalone](https://github.com/YotoStoryDeck/StoryDeck-Touch/wiki/Dual-Mode-Operation-Core-vs-Standalone)**: Complete comparison between managed Core and standalone Direct-to-Cloud firmware.
