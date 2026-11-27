# 16x16 Pixel Art Engine & Chapter Artwork Studio

Physical Yoto Players feature a front-facing **16×16 RGB LED pixel grid**. **StoryDeck Core** includes a built-in Chapter Artwork Studio and multi-tier icon search/synthesis pipeline (`routes/admin_curation.py`, `core/ai_service.py`) so every Audiobookshelf chapter and Yoto Make-Your-Own (MYO) track displays vibrant pixel art—with curated item icons reused automatically across devices, offline copies, and card swaps.

---

## 🎨 1. Multi-Tier Icon Search & Synthesis Pipeline

When searching for chapter artwork via **`GET /api/admin/icons/search?q=<term>`** (or **Auto-Match Icons** across an entire book), StoryDeck Core resolves artwork across four priority tiers:

1. **Tier 0 — Existing Household Yoto Library:** Searches your household's existing Yoto MYO/retail card icons so familiar icons are reused automatically without duplicate downloads or API calls.
2. **Tier 1 — Community Icon Library (`yotoicons.com`):** Real-time community pixel art search requiring **zero API keys**.
3. **Tier 2 — Tinker Icons (`api.tinker.audio`):** Optional developer integration when `TINKER_API_KEY` is configured under **Admin → Settings → Tinker Icons**.
4. **Tier 3 — AI Chapter Art Synthesis (`core/ai_service.py`):** Optional on-demand curated generation using **OpenRouter**, **Google Gemini**, or **Anthropic Claude** (`AI_CHAPTER_ART_ENABLED=true`). Strict listener-safety negative prompting prevents scary or inappropriate imagery, and admins retain manual override control.

---

## 🎛️ 2. Using the Web Admin Tracklist & Chapter Studio

Open **Admin Portal (`/admin#library`)**, click any cover art thumbnail, title, or **`🎵 Tracks`** button:

1. **Inspect & Rename Tracks:** View chapter titles, timestamps, durations, and existing 16×16 pixel previews (`GET /api/admin/media/<media_id>/tracks`, `PUT /api/admin/media/<media_id>/tracks`).
2. **Auto-Match All Chapters (`POST /api/admin/media/<media_id>/auto-match-icons`):** Automatically matches chapter names against icon search results in one click.
3. **Custom Upload, URL or Community Pick (`POST .../tracks/<idx>/icon` & `batch-icon`):**
   - Upload any image file, paste an image URL, or pick from search results and apply it to one track or batch-selected chapters.
   - **Chapter Number Corner Overlay:** Optionally burn crisp 16×16 legible chapter numbers into any corner (`top-right`, `top-left`, `bottom-right`, `bottom-left`) using `render_16x16_icon_with_overlay()`.
4. **MYO vs Audiobookshelf Storage Behavior:**
   - **Yoto MYO Cards (`yoto_myo`):** Uploads rendered 16×16 PNGs directly to Yoto Cloud (`upload_display_icon`) and updates the card playlist (`update_card_playlist`), while saving local fallback copies for instant preview.
   - **Audiobookshelf Books (`abs`):** Saves rendered 16×16 PNGs persistently under `/app/data/custom_icons/<media_id>_<idx>.png` (`CUSTOM_ICONS_DIR`) so every slot, offline upload, or Touch/Kiosk screen playing that audiobook inherits the custom chapter art.
   - *(Notice: Official retail Yoto cards are read-only on Yoto Cloud; attempts to modify retail tracks return `HTTP 400`.)*

---

## 📡 3. Serving & Procedural Rendering of Icons to Yoto Hardware (`/s/icon/*`, `core/bridge/icons.py`)

During streaming playback, virtual MYO playlists register StoryDeck Core's public icon URLs:
- Card/slot icon: `https://<your-domain>/s/icon/<slot_id>.png`
- Chapter/track icon: `https://<your-domain>/s/icon/<slot_id>/<track_idx>.png`

When no custom chapter icon exists in `CUSTOM_ICONS_DIR` (`/app/data/custom_icons/<abs_item_id>_<0-indexed>.png`), `render_track_icon_png()` (`core/bridge/icons.py`) dynamically generates a 16×16 RGB PNG from the book's cover art and chapter number supporting 9 procedural styles (`?style=<style>`):
- **`cover-tr` (Default), `cover-tl`, `cover-bl`, `cover-br`:** Downscales the book cover to 16×16 RGBA and stamps a contrast-aware 3×4 pixel chapter number into the selected corner.
- **`cover-big`:** Darkens the 16×16 book cover and draws large centered 2×-scaled chapter digits.
- **`cover`:** Pure 16×16 downscaled book cover with no digits.
- **`number`:** Solid vivid background sampled from the book cover's average color with centered large chapter digits.
- **`progress`:** 16×16 book cover with a 16-pixel bottom progress bar reflecting `(track.end_time / book_duration)`.
- **`random`:** Deterministic symmetrical 8×8 Invader-style pixel sprite seeded by `slot_id:track_idx` using vivid colors sampled from the book cover.

For offline copies (`OfflineTranscodeManager`), Core uploads both the full book cover (`POST /media/coverImage/user/me/upload` via `upload_abs_cover_to_yoto()`) and each track's 16×16 PNG (`POST /media/displayIcons/user/me/upload` → `yoto:#<mediaId>`) directly to Yoto Cloud alongside the MP3 tracks so cover art and chapter icons continue displaying on the Yoto app and the player's LED matrix even with zero Wi-Fi connection.
