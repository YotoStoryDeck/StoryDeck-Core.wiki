# Multi-Child Profiles & Content Curation

StoryDeck Core allows parents to curate distinct listening environments for multiple children sharing a single home and family audio collection.

---

## 🧒 1. Multi-Child Profile Model

Rather than showing every audiobook, podcast, and Yoto card on a bedside screen, StoryDeck Core segments libraries into individual **Profiles**.

```mermaid
flowchart TD
    Catalog["Unified Master Catalog\n(Audiobookshelf + Yoto Cards)"]
    
    subgraph Rules["Parental Curation Rules"]
        TagRules["Audiobookshelf Child Account Tags\n(e.g., `Children`, `Toddler`)"]
        DirectAssign["Direct Card Whitelisting\n(Curation Matrix Toggles)"]
    end
    
    subgraph Profiles["Child Profiles"]
        P1["Profile 1: Alex\n(Assigned Yoto: Bedroom Mini)\n(ABS Account: `alex`)"]
        P2["Profile 2: Sam\n(Assigned Yoto: Playroom Player)\n(ABS Account: `sam`)"]
    end

    Catalog --> Rules
    Rules --> P1
    Rules --> P2
```

### Profile Parameters
Configured via the **Child Profile Configuration** modal in the Web Admin dashboard:

1. **Profile Identity:**
   - **Child Display Name:** Friendly name displayed on the StoryDeck Touch profile carousel (e.g., *Alex*).
   - **Profile ID (Slug):** Unique URL-safe identifier (e.g., `alex`).
2. **Profile Picture & Avatar (ESP32 Touchscreen Picker):**
   - **Uploaded Photo / Image URL:** Custom portrait downscaled for profile switching and active child playback headers.
   - **Signature Color & Monogram:** Fallback palette swatch and 1–2 letter monogram rendered when no custom photo is provided.
3. **Audiobookshelf User Binding:**
   - **User Account:** Dropdown selecting the child's Audiobookshelf user. Core links their profile and enforces their allowed libraries, tag restrictions, and content permissions automatically without manual tokens.
   - **Advanced Overrides (Optional):** Custom API token and optional tag filter override.
4. **Yoto Player Hardware Routing:**
   - **Primary Yoto Player:** Default physical Yoto player targeted when tapping playback on this child's bedside controller.
   - **Available / Additional Yoto Devices:** Checkbox list allowing access to communal or secondary bedroom players.

---

## 🏷️ 2. Tag-Based Content Curation & Curation Matrix

StoryDeck Core provides a multi-layered curation architecture:

1. **4-State Permission Matrix:**
   - In the Web Admin Curation Matrix (`/admin`), parents manage access across 4 states per book and profile:
     - **Allow (`allow`):** Explicitly grant access regardless of general tags.
     - **Exclude (`exclude`):** Explicitly hide content from that child's bedside screen.
     - **Highlight (`highlight`):** Pinned favorite (⭐) that stays sticky at the front of the catalog grid.
     - **Inherit (`inherit`):** Fallback to default Audiobookshelf tags and shared household rules.
2. **Physical Card Ownership Weighting (`has_physical`):**
   - Cards can be tagged as physically owned (`🎴 Physical`) or digital-only (`📱 Digital`).
   - Discovery weighting automatically down-weights physical cards so digital-only items appear prominently on the touchscreen.
   - An optional profile setting (`hide_physical`) allows parents to completely hide physically owned cards from the bedside display.
3. **Atomic Whole-Series Discovery Rotation:**
   - Rather than rotating individual books and fracturing series, Core's discovery rotation (`catalog_rotation_limit`, `catalog_rotation_hour`) rotates entire book series together.
   - Ensures Book #1 or the lowest unplayed book is always introduced first.
4. **Predetermined Series Covers:**
   - On every catalog pull, Core precomputes `series_cover` and `series_cover_id` directly on each catalog item, so microcontrollers and Tablet Kiosks do not need to perform expensive runtime lookups.

> [!TIP]
> For a complete architectural breakdown of the 6-phase order of operations, physical card down-weighting math, and whole-series rotation algorithms, see **[Catalog Rotation & Curation Matrix](Catalog-Rotation-and-Curation-Matrix)**.

*(Note: Bedtime lockouts and sleep timer countdowns are not part of Core profile fields; they are managed on physical hardware via the Grown-Ups PIN menu on the StoryDeck Touch controller. Volume ceilings and day/night mode limits are managed natively within the official Yoto smartphone app).*

