# Listener Profiles & Content Curation

StoryDeck Core lets you set up separate **Listener Profiles** so each person or room in your home sees only the audiobooks, podcasts, and Yoto cards curated for them.

---

## 🎧 1. How Listener Profiles Work

```mermaid
flowchart TD
    Catalog["Master Library\n(Audiobookshelf + Yoto Cards)"] --> Rules["Curation Rules\nTags & Per-Title Toggles"]
    Rules --> P1["Listener Profile 1: Alex\n(Assigned Yoto: Room Speaker A)"]
    Rules --> P2["Listener Profile 2: Sam\n(Assigned Yoto: Room Speaker B)"]
```

When creating or editing a Listener Profile in **Admin → Listener Profiles**, you can configure:
1. **Name & Avatar:** Display name, custom portrait photo (or monogram + color badge), and URL-friendly profile ID.
2. **Audiobookshelf Account Link (Optional):** Link to a matching Audiobookshelf user account so StoryDeck automatically inherits their allowed libraries, tags, and listening progress.
3. **Assigned Yoto Players:** Choose a default Yoto Player plus any additional players that profile is allowed to target.
4. **Separate Display Limits:** Set a focused rotation limit for small **ESP32 Touch** screens (default `60` items) while optionally showing the full approved library on **Tablet Kiosks** (`0` = unlimited).

---

## 🏷️ 2. Content Curation & Series Ordering

- **4-State Curation Matrix (`/admin`):** Set any book or card per Listener Profile to **Allow** (always show), **Exclude** (hide), **Highlight (`★`)** (pin to the top of the grid), or **Inherit** (follow Audiobookshelf tags and shared defaults).
- **Physical Card Ownership:** Mark cards you already own as plastic **Physical** cards so digital-only titles surface first—or enable **Hide Physical** on a profile to show only digital cards on the screen.
- **Whole-Series Ordering:** Discovery rotation keeps multi-book series together and introduces Book #1 (or the next unfinished book) first so sequels do not appear out of order.
- **Custom Yoto Series Overrides:** Group unnumbered commercial or MYO Yoto cards into ordered custom series directly from **Admin**.

> [!TIP]
> For full details on discovery ranking and permission precedence, see **[Catalog Rotation & Curation Matrix](Catalog-Rotation-and-Curation-Matrix)**.
