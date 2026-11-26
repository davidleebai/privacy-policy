# YouTube Direct Answer (Chrome Extension)

A Manifest V3 Chrome extension that adds a **✨ Quick Answer** button when hovering over any YouTube thumbnail. With **1 click**, it gets the direct answer promised by the video's title **in the video's original language** — without watching the video.

## Two Built-in Engines

1. **YouTube Native "Ask" (Default — Free, Zero API Keys or Quota Errors):**
   - Opens (and reuses) a compact floating popup window on the side of your screen without leaving your YouTube feed.
   - Immediately mutes & pauses the video (`early-mute.js` at `document_start`) so zero audio plays.
   - Automatically clicks YouTube's built-in **Ask** button (directly or via the `...` overflow menu), expands the native Ask chat panel to fill the window, and submits the title question in the **video's own language** (Portuguese, English, Spanish, French).
2. **Gemini 4 Hydrogen Inline Popover (Optional):**
   - Uses `gemini-4-hydrogen` first, with automatic high-demand (`503` / `429`) failover across `gemini-4-argon` → `gemini-3.5-flash-lite` → `gemma-4-31b-it`, responding in the original language of the video.

## Installation / Reload

1. Open `chrome://extensions/`.
2. Enable **Developer mode** and click **Load unpacked** (or **↻ Reload** if already installed) on:
   `c:\Users\david\OneDrive\Documentos\Antig\youtube-resposta-direta`
3. Refresh YouTube (`F5`), hover over any thumbnail, and click **✨ Quick Answer**.
