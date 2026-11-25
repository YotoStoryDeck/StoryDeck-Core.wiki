# Catalog Rotation Engine & Curation Matrix Specification

This document provides the definitive architectural specification for the **StoryDeck Curation Matrix**, the **Deterministic Daily Discovery Rotation Engine**, and the exact **Order of Operations** that governs how audiobooks, podcasts, and Yoto cards are selected, weighted, clustered, and displayed on bedside StoryDeck Touch controllers and Tablet Kiosks.

---

## 🏛️ 1. Architectural Philosophy: Profile vs. Device Curation

A fundamental architectural question in smart audio environments is: **Does the physical room device or the child profile own library curation and rotation?**

```mermaid
flowchart TD
    subgraph CoreMode["StoryDeck Core Mode (Managed — Single Source of Truth)"]
        ProfileConfig["Child Profile Configuration\n(Alex / Sam / Nursery)\n• Curation Matrix (4-State Permissions)\n• catalog_rotation_limit (Touch: 60, Kiosk: 0)\n• catalog_rotation_hour (default: 3:00 AM)\n• hide_physical (True/False)"]
        ServerEngine["Core Curation & Rotation Pipeline\n(/api/kids/<profile>/catalog)"]
        TouchClient["Bedside Touch Display / Tablet Kiosk\n• Hardware constraints ONLY (player_lock, PIN, brightness)"]

        ProfileConfig --> ServerEngine
        ServerEngine -->|"Precomputed 160x254 Catalog JSON"| TouchClient
    end

    subgraph StandaloneMode["Standalone Mode (Direct-to-Cloud — Zero Server)"]
        SDCard["MicroSD / Flash (/config/curation.json)\n• Pinned Cards (s_pinned_ids)\n• Physical Tags (s_physical_ids)\n• Local hide_physical flag"]
        ESP32Local["On-Device ESP32 Catalog Loader\n• Direct HTTPS to api.yotoplay.com\n• Local Web Portal (/settings?tab=curation)"]

        SDCard <--> ESP32Local
    end
```

### The Architectural Rule of Precedence
1. **In StoryDeck Core Mode (Managed):**
   * **The Child Profile is the 100% authoritative owner of content curation and rotation.**
   * When a bedside display or Tablet Kiosk connects to Core, it requests `GET /api/kids/<profile_slug>/catalog`. The Core server computes the library mix, evaluates parent permissions, executes the atomic series cluster rotation, and returns the finished JSON payload.
   * **Device Settings in Core Mode NEVER override Profile Curation:** Hardware settings configured on the device or under the Core Web Admin *Hardware Displays* tab govern **physical hardware constraints only** (`player_lock` to force audio to a specific bedroom speaker, `parent_pin` for the Grown-Ups gate, display sleep timeout, and night-clock hours). Any rotation hour or card limit controls displayed on a device card in Core are purely fallback defaults for unassigned/quarantined devices; once a display is assigned to a profile, the **Profile's settings unconditionally supersede the device**.
2. **In Standalone Mode (Direct Yoto Cloud):**
   * Because there is no Core server, database, or concept of child profiles in Standalone Mode, **Device Curation is the sole curation layer**.
   * The ESP32 controller stores pinned card IDs and physical ownership flags directly on its MicroSD card (`/sd/config/curation.json`) or internal NVS flash, configured via the device's local web portal (`http://<device-ip>/settings?tab=curation`).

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
| **Manual Yoto Series** | `series`, `series_order` | `TEXT` | `media_series_overrides` table | Yoto Cards | Parent-curated series & decimal sequence override (`is_series_overridden=true`); survives upstream syncs. |
| **Auto Series / Multi-Series** | `series_list`, `series_order` | `JSON / TEXT` | `media_items.raw_metadata` | Global Media | Auto-extracted series memberships (joined with manual overrides in `get_catalog_matrix()`). |
| **Predetermined Cover**| `series_cover`, `series_cover_id` | `URL String` | Computed on Read | Catalog API | Direct URL of Book #1 cover art; eliminates client-side cover discovery. |
| **Player Lock** | `lock_player`, `locked_player_id` | `BOOLEAN / TEXT` | `esp32_devices` table | Hardware Device | Forces playback commands to target a specific bedroom Yoto speaker. |

---

## ⚙️ 3. The 6-Phase Order of Operations Pipeline

Whenever a client requests `/api/kids/<profile_slug>/catalog`, StoryDeck Core processes the family audio library through a strict, six-phase pipeline:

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
Every candidate media item is evaluated against the active Child Profile using the 4-state matrix:
1. **`exclude` (Highest Priority Suppression):**
   * If a book is explicitly marked **Exclude** for this child, it is dropped immediately. Tag rules, favorites, and physical ownership cannot override an explicit exclusion.
2. **`highlight`:**
   * Explicitly grants access to the child and sets `is_highlight = 1`. Marked with a ⭐ badge and prioritized for Tier 2.
3. **`allow`:**
   * Explicitly grants access to the child, bypassing general tag restrictions. The item enters the candidate pool for rotation.
4. **`inherit` (Fallback State):**
   * Access is determined by inheritance:
     - For Audiobookshelf content: Checks if the item's library tags match the child's allowed ABS tags (e.g. `Children`, `Bedtime`, `Toddler`).
     - For Yoto content: Checks global household rules (`include_all` for commercial cards, `include_myo_by_default` for playlists).

---

### Phase 3: Physical Suppression Gate (`hide_physical`)
* Parents who maintain physical cards in bedside binders or wooden displays often want the touchscreen dedicated exclusively to discovering digital-only content.
* If the active profile has `hide_physical: true`, any item with `has_physical: true` is dropped before tier allocation.

---

### Phase 4: Tier Partitioning (Recent vs. Highlights vs. Pool)
Surviving items are partitioned into three functional tiers:
* **Tier 1 — Recently Played (Sticky Top 8):**
  - Items with active playback history for this child (`last_played_at`).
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
> **The Broken Sequel Problem:** Standard rotation algorithms rotate books individually. In a multi-book series (e.g. *The Chronicles of Narnia* or *Magic Tree House*), individual rotation frequently leaves a child with Book #4 and Book #7 on their display while Books #1, #2, and #3 are rotated out!

StoryDeck eliminates broken sequels through **Atomic Whole-Series Clustering**:
1. **Series Grouping:**
   - Every item is mapped by its primary `series` and secondary `series_list` tags.
   - Books belonging to the same series are clustered together and sorted by numerical sequence (`_book_seq_key`: `#1`, `#2`, `#3`...).
2. **Whole-Series Recursive Pull:**
   - When any book in Tier 1 (Recently Played) or Tier 2 (Pinned Highlights) is added to the final catalog, the engine **automatically pulls all sister books in that series into the catalog alongside it**.
   - If a child listened to *Harry Potter #3*, Books #1, #2, #4, #5, #6, and #7 are atomically pulled into the catalog so the full series remains accessible.

---

### Phase 6: Deterministic Seeded Hash & Physical Down-Weighting
For all remaining unpulled items in Tier 3 (Discovery Pool):
1. **Cluster Representative:**
   - Standalone books form single-item clusters (`card:<id>`).
   - Series form whole-series clusters (`series:<name>`). The lowest-sequence unplayed book (typically Book #1) serves as the cluster's representative ID (`rep_id`).
2. **Deterministic Daily Seed:**
   - To provide stability throughout a child's day while delivering fresh variety overnight, rotation is deterministic:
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
* In early prototypes before multi-child profiles existed, rotation limits were stored at the hardware device level.
* When Multi-Child Profiles and the Curation Matrix were engineered, rotation limits (`catalog_rotation_limit`) and refresh hours (`catalog_rotation_hour`) were moved to the **Child Profile** (allowing a 4-year-old toddler to have a tight 40-card rotation refreshed at 3:00 AM, while an 8-year-old sibling has a 120-card rotation refreshed at 6:00 AM).
* Any residual rotation inputs in device-level modals are purely fallback defaults; in all active operations, **the Profile configuration takes total precedence**.

---

## 🔗 5. Cross-References & Related Documentation

- **[Multi-Child Profiles & Content Curation](Multi-Child-Profiles-&-Curation.md)**: Profile setup, ABS account linking, and child tag assignments.
- **[Admin Portal User Guide](Admin-Portal-User-Guide.md)**: Step-by-step walkthrough of the Curation Matrix spreadsheet and batch operations.
- **[REST API Specification](REST-API-Specification.md)**: Endpoints for `POST /api/admin/catalog/refresh/<profile>`, `PUT /api/admin/profiles/<profile>`, `POST /api/admin/media/<id>/series`, and `/api/kids/<profile>/catalog`.
- **[Dual-Mode Operation: Core vs Standalone](https://github.com/YotoStoryDeck/StoryDeck-Touch/wiki/Dual-Mode-Operation-Core-vs-Standalone)**: Complete comparison between managed Core and standalone Direct-to-Cloud firmware.
