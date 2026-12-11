# YT Keyword & Rank Tracker

**All in One AI Powered YouTube Suite** — a Manifest V3 Chrome Extension built with vanilla JavaScript, HTML, and CSS that helps YouTube creators analyze keyword opportunity scores, discover long-tail autocomplete keywords, track Top-50 search rankings, rewrite video titles & descriptions with Gemini AI, generate high-reach `#keywords` and Studio tags, and craft high-CTR thumbnail prompts for `gemini.google.com`.

## Add to Chrome
Click -> https://chromewebstore.google.com/detail/kbmpbggbagcdpjhcgkknaobbapjhocoe?utm_source=item-share-cb

---

> [!IMPORTANT]
> **Save Your Free Daily YouTube API Quota:** Keep the **YouTube Search Analysis** switch **OFF** (in the top bar of the extension popup, or by clicking **Off** on the YouTube search widget) during regular YouTube browsing. Every uncached YouTube search uses **102 units** out of Google's free 10,000 daily quota—turn the switch **ON** only when actively doing keyword research.

---

## Architecture Overview

The extension is split into three isolated Manifest V3 contexts that communicate exclusively through `chrome.runtime.sendMessage` and persist state in `chrome.storage.local`:

```mermaid
flowchart LR
  subgraph YT["YouTube Search Page (/results)"]
    CS["content.js\n(SPA Observer + Closed Shadow DOM + Rank Badges)"]
  end

  subgraph POP["Extension Toolbar Popup"]
    UI["popup/popup.html + popup.js\n(Settings, Rank, Optimize SEO, Saved & CSV)"]
  end

  subgraph SW["Background Service Worker"]
    BG["background.js\n(Message Router, Scoring Engine, SEO Optimizer, 24h Cache)"]
    ST[("chrome.storage.local\nAPI Key, 24h Cache, Rank History, Last Optimization")]
  end

  subgraph APIs["External Google Endpoints"]
    YTAPI["YouTube Data API v3\n(search, videos, channels)"]
    SUG["Google Suggest API\n(YouTube Autocomplete)"]
  end

  CS -- "ANALYZE_KEYWORD / FETCH_SUGGESTIONS" --> BG
  UI -- "VALIDATE_API_KEY / CHECK_RANK / OPTIMIZE_VIDEO / CLEAR_CACHE" --> BG
  BG <--> ST
  BG --> YTAPI
  BG --> SUG
```

### Project Structure

| File | Role |
| --- | --- |
| `manifest.json` | Manifest V3 declaration (`storage`, `activeTab`, scoped host permissions, service worker, popup action, `document_idle` content script). |
| `background.js` | Stateless MV3 service worker handling all network requests, Opportunity Score calculations, 24-hour keyword caching, rank pagination, and API error mapping. |
| `content.js` | YouTube SPA navigation observer (`yt-navigate-finish`, `yt-page-data-updated`, `popstate`, and throttled `MutationObserver`), closed Shadow DOM sidebar widget injector, Dark/Light theme synchronizer, and `requestAnimationFrame`-batched rank badge annotator. |
| `popup/popup.html` | Accessible 5-tab popup markup (`Rank`, `Optimize`, `Tags`, `Thumb`, `Saved`) plus header Info (`i`) guide icon, animated Gear Settings icon, and YouTube Search ON/OFF bar. |
| `popup/popup.css` | Light/Dark theme-aware styling (`prefers-color-scheme`) for the 450px extension popup. |
| `popup/popup.js` | Popup controller managing YouTube & Gemini API key settings, search ON/OFF switch, active-tab pre-fill, rank tracking, AI-enhanced SEO optimization, `#keywords` & tags generation, AI High-CTR Thumbnail Prompt Architect for `gemini.google.com`, saved keywords, and RFC-4180 CSV export. |
| `icons/` | PNG extension icons (`16x16`, `48x48`, `128x128`) and vector source (`icon.svg`). |
| `docs/` | Static GitHub Pages-ready `privacy.html` and `support.html` (embedded PayPal Hosted Button). |

---

## How Each Feature Works

### 1. Keyword Opportunity & Competition Analysis (`ANALYZE_KEYWORD`)
When you search on `https://www.youtube.com/results?search_query=...`, `content.js` sends the active search query to `background.js`:

1. **24-Hour Cache Check:** `background.js` normalizes the keyword (trimmed, lowercase) and checks `keywordCache` in `chrome.storage.local`. If a cached entry is less than 24 hours old (and you didn't click **Refresh**), it returns immediately using **0 API quota units**.
2. **Minimal 3-Call API Batching (102 quota units total):**
   - `youtube/v3/search` (`maxResults=10`, `type=video`) — fetches the top 10 ranking videos (100 units).
   - `youtube/v3/videos` (`part=statistics,snippet`, comma-separated IDs) — fetches views, likes, and publish dates for all 10 videos in **1 call** (1 unit).
   - `youtube/v3/channels` (`part=statistics`, unique comma-separated channel IDs) — fetches subscriber counts for all unique channels in **1 call** (1 unit).
3. **Opportunity Score (0–100) Formula:**
   The score combines three weighted factors designed to surface keywords with strong demand where smaller or newer channels can still rank:
   - **View-to-Subscriber Ratio (45% weight):** Computes `views / max(subscribers, 100)` per video, blends the mean and median ratio (to prevent a single viral outlier from skewing results), and log-scales it to `0–100`. Higher views on smaller channels produce a higher score.
   - **View Velocity (35% weight):** Computes average `views / ageDays` across the top 10 videos and log-scales it to `0–100` to measure active audience demand.
   - **Recency / Freshness (20% weight):** Measures the share of top-10 videos published within the last 365 days blended with exponential decay on median video age, rewarding niches where fresh uploads break into the top 10.
   - **Rating Tiers:**
     - **70–100:** `High` Potential (Green)
     - **40–69:** `Medium` Potential (Amber)
     - **0–39:** `Low` Potential (Red)
4. **Local Persistence:** The score, breakdown, metrics (`Avg. Views`, `Avg. Subs`, `Top Vid Age`), and top-10 snapshot are saved with a timestamp in `chrome.storage.local` (pruned to the 200 most recent keywords).

### 2. Long-Tail Autocomplete Keyword Expansion (`FETCH_SUGGESTIONS`)
- Queries `https://suggestqueries.google.com/complete/search?client=firefox&ds=yt&q={query}` — completely free and works **even without a YouTube API key**.
- Base suggestions load automatically on every YouTube search.
- Clicking **Expand A–Z** queries `{query} a` through `{query} z` in throttled batches of 6 concurrent requests (`Promise.allSettled`), deduplicates results case-insensitively while preserving base suggestions first, and offers per-keyword **Copy** buttons plus **Copy All**.

### 3. YouTube Page Overlay & Rank Badges (`content.js`)
- **YouTube Search ON/OFF Switch:** Toggle **YouTube Search Analysis** ON or OFF anytime from the top bar of the extension popup (or click **Off** directly on the YouTube search widget header) to pause automatic search analysis and use **0 daily API quota** during regular YouTube browsing.
- **SPA Detection:** YouTube is a Single Page Application that changes pages without full browser reloads. `content.js` listens to `yt-navigate-finish`, `yt-page-data-updated`, and `popstate`, backed by a leading+trailing throttled `MutationObserver` and short post-navigation mount retries so updates are never starved by YouTube's continuous DOM activity.
- **Closed Shadow DOM Widget:** Mounts at the top of the active `ytd-search:not([hidden])` right-hand `#secondary` column (automatically revealing `#secondary` or creating a matching right-hand column when YouTube leaves it empty). Closed Shadow DOM prevents any CSS collision with YouTube.
- **Dark & Light Mode Sync:** Watches YouTube's `dark` attribute on `<html>`, opaque background luminance, and OS `prefers-color-scheme` changes to adapt themes automatically.
- **Organic Rank Badges (`#1`, `#2`, ...):** Finds organic video cards (`ytd-video-renderer` and `yt-lockup-view-model`) while excluding ads, promoted slots, and shelves, then attaches non-intrusive rank badges in batches of 20 using `requestAnimationFrame` + `scheduler.yield()` so scrolling remains smooth.

### 4. On-Demand Video / Channel Rank Checker (`CHECK_RANK`)
- Accessible in the popup's **Rank Tracker** tab.
- Accepts a full YouTube video URL (`watch?v=`, `youtu.be/`, `/shorts/`, `/embed/`, `/live/`), raw 11-character video ID, channel ID (`UC...`), channel URL, or `@handle`.
- If given a `@handle`, resolves it to a canonical Channel ID via `youtube/v3/channels?forHandle=...` (1 quota unit).
- Paginates `youtube/v3/search` using `nextPageToken` up to **50 results max** to report the exact position (`#1`–`#50`) or `Not in top 50`, stores only the **10 most recent unique checks** in `rankHistory` (with automatic deduplication and a 1-click **Clear** button).

### 5. Video Title & Description SEO Optimizer (`OPTIMIZE_VIDEO`)
- Accessible in the popup's **Optimize** tab (and auto-selected with your video URL pre-filled when opened on a YouTube video tab).
- Paste any YouTube video link (`watch?v=`, `youtu.be/`, `/shorts/`, or 11-character ID) and optionally specify a target keyword (if left blank, the focus keyword is auto-detected from the video's title and tags).
- Fetches the video's current title, description, and tags (`youtube/v3/videos`, 1 unit), pulls live YouTube Autocomplete search phrases (0 units), and inspects top-10 competitor title patterns (reusing the 24h cache when available).
- Produces:
  - **SEO Audit Score (0–100)** split across Title (50 pts) and Description (50 pts) with pass/improve checklists (character length, front-loaded keyword, CTR hook, opening 180-character search snippet, description depth, `0:00` Key Moments chapters, hashtag count, and autocomplete coverage).
  - **3 Suggested Title Rewrites** (*Search-First*, *Curiosity / High-CTR*, *Long-Tail Intent*) kept under 68–70 characters with one-click **Copy** buttons — automatically upgraded with **Gemini AI** when a free Gemini API key is configured in Settings (gracefully falling back to the built-in SEO engine if no Gemini key is set).
  - **Description Search Checklist (`0–50`) + AI Rewritten Description** detailing exact pass/improve recommendations (opening 180-character search snippet, word depth, `0:00` Key Moments chapters, hashtag count, and related search phrase coverage), plus a Gemini-crafted, human-sounding **AI Rewritten Description** built directly from your original description to cover every missing SEO element (with live word/character count and one-click **Copy Description**).
  - **Missing YouTube Search Terms** chips you can copy individually or all at once.
  - Persists your last optimization in `chrome.storage.local` so closing the popup to paste into YouTube Studio does not lose your suggestions.

### 6. High-Reach Keywords (`#`) & Comma-Separated Tags Generator (`GENERATE_TAGS`)
- Accessible in the popup's **Tags** tab (pre-filled with your active YouTube search query when opened on `/results`).
- Enter any video title or comma-separated sample keywords (plus an optional niche/category).
- Mines multi-angle live YouTube Autocomplete demand (base seed, broad niche stem, `how to`, `tutorial`, `tips`, `best`, and current year) at **0 YouTube API quota units**—with an optional **Deep Niche Scan** toggle to also mine tags directly from the top 8 ranking competitor videos in your niche.
- Generates two separate, ready-to-copy outputs:
  - **Recommended `#Keywords` (Hashtags):** Up to 15 niche-reach `#hashtags` (top 5 highlighted for video descriptions) with individual click-to-copy, **Copy Top 5**, and **Copy All #**.
  - **Comma-Separated Tags:** Packed cleanly under YouTube Studio's 500-character limit in an editable box with a live tag & character counter and one-click **Copy Tags**.

### 7. AI High-CTR Thumbnail Prompt Architect (`GENERATE_THUMBNAIL_PROMPTS`)
- Accessible in the popup's **Thumb** tab — works **100% on Google's Free Tier** (and even without a Gemini key using the built-in template engine).
- Enter your video title or concept (or click **Use Active Tab** on any YouTube video/search page), choose a **Visual Style** (*High-CTR Creator*, *Tech / Clean Modern*, *Dramatic / Cinematic*, *Before vs. After*, *Minimal Bold*, *Gaming / Neon*) and **CTR Emotion / Hook** (*Curiosity*, *Shock*, *Urgency*, *Desire*, *Authority*, or *Auto*), optionally add bold 2–4 word text, and toggle *"I'll attach my own face or product photo inside gemini.google.com"* when you plan to drop your own photo into Gemini.
- Uses Gemini's free text models to act as a YouTube CTR Art Director and engineer **3 distinct, A/B-testable concepts** (*Curiosity Gap*, *Bold Contrast*, *Pattern Interrupt*) — each with CTR psychology rationale, suggested bold text hook, 3-color contrast palette swatches, and a ready-to-paste `16:9` prompt tailored for free image generation on `gemini.google.com`.
- Click **Copy & Open Gemini ↗** on any concept to copy the prompt and jump straight to `gemini.google.com/app`.

### 8. Saved Keywords, Clear All & CSV Export
- Lists all cached keyword analyses from `chrome.storage.local` with instant text filtering, individual delete controls, and a 1-click **Clear All** button.
- **Export CSV** builds an RFC-4180 escaped `.csv` file (with a UTF-8 BOM for clean Excel import and formula-injection neutralization) containing Keyword, Opportunity Score, Rating, Avg Views, Avg Subscribers, Top Video Age, Avg Views/Day, View-to-Sub Ratio, Videos Sampled, Timestamp, and Cache Freshness.

### 9. Built-In Info (`i`) Guide & Creator Contact
- Accessible via the **`i`** icon in the top-right header next to Settings.
- Provides a quick 7-step walkthrough for every feature, daily quota-saving tips, privacy overview, and a **Contact the Creator** card (`kawshalya.biz@gmail.com` with 1-click **Copy Email**).

### 10. Support Creator with PayPal
- Accessible via the sticky **♥ Support Creator** button at the bottom of the extension popup.
- Opens your official PayPal Hosted Button checkout directly in a new tab—no backend server required and 100% Manifest V3 CSP compliant (zero remote scripts loaded inside the extension).
- A standalone branded web page embedding the PayPal Hosted Button SDK snippet is also included at `docs/support.html` for optional GitHub Pages hosting alongside `docs/privacy.html`.

---

## Setup & Installation

1. **Get a free YouTube Data API v3 Key:**
   - Go to [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
   - Navigate to **APIs & Services → Library**, search for **YouTube Data API v3**, and click **Enable**.
   - Navigate to **APIs & Services → Credentials → Create Credentials → API Key**.
2. **Load Unpacked in Chrome:**
   - Open `chrome://extensions/` and enable **Developer mode** (top-right).
   - Click **Load unpacked** and select this project folder.
   - Pin **YT Keyword & Rank Tracker** to your Chrome toolbar.
3. **Configure Your API Keys:**
   - Click the extension icon, click the **Gear (⚙)** icon in the top-right header, paste your **YouTube Data API v3** key, and click **Save & Validate Key** (verified with a lightweight 1-unit test call).
   - *(Optional for AI Features)* Get a free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey), paste it in the **Gemini AI API Key** card inside Settings, and click **Save & Validate Key** to unlock AI-powered title & human-friendly description rewrites in **Optimize** and custom AI art-directed prompts in **Thumb** for `gemini.google.com`.

---

## API Quota & Caching Notes

> [!TIP]
> **Recommended Best Practice:** Leave **YouTube Search Analysis** switched **OFF** when you are just watching or browsing YouTube normally. When switched **OFF**, the extension uses **0 YouTube API quota units** on YouTube searches while still letting you use **Rank**, **Optimize**, **Tags**, and **Saved** on demand.

Google provides **10,000 free YouTube Data API v3 quota units per day** per project:
- **YouTube Search Analysis (OFF):** 0 units
- **Validate API Key:** 1 unit
- **Keyword Analysis (uncached):** 102 units (100 for `search` + 1 for `videos` + 1 for `channels`)
- **Keyword Analysis (cached < 24h):** 0 units
- **Rank Check (Top 50):** 100 units (plus 1 unit if resolving a `@handle`)
- **Video SEO Optimizer:** 1 unit for video metadata (plus 0 units if the focus keyword is cached < 24h, or 100 units for optional top-10 competitor title patterns; gracefully degrades to autocomplete-only if quota is exceeded)
- **Keywords (`#`) & Tags Generator (Standard):** 0 units (uses live YouTube Autocomplete)
- **Keywords (`#`) & Tags Generator (Deep Niche Scan):** 101 units (mines top-ranking competitor video tags)
- **Autocomplete & Expand A–Z:** 0 units (uses Google Suggest, not YouTube Data API)

If your daily quota is exhausted (`HTTP 403 quotaExceeded`), the extension displays a clear notice while continuing to serve cached analyses and free autocomplete suggestions.

---

## Privacy & Security

- **Local-Only Storage:** Your API keys, 24-hour keyword cache, and top-10 rank history remain strictly inside your browser's `chrome.storage.local`.
- **Official Google Endpoints Only:** Network requests go only to Google's official `www.googleapis.com`, `suggestqueries.google.com`, and (when a Gemini key is configured) `generativelanguage.googleapis.com` endpoints.
- **Strict Input Validation & Manifest V3 Compliance:** Client-side and background-worker validation blocks HTML tags, scripts, dangerous URI schemes, SQL/code injection snippets, and malformed API keys. Zero inline scripts, zero inline event handlers, zero `eval()`, and zero `innerHTML`.

## Contact

Have feedback, feature ideas, or business inquiries? Email **kawshalya.biz@gmail.com**.

---

## Troubleshooting

- **"Page Refresh Needed" after reloading the extension:** Whenever you reload an unpacked extension in `chrome://extensions/`, Chrome disconnects the old content script in already-open tabs. Click the **Refresh YouTube Tab** button in the widget or press `Cmd+R` / `F5`.
- **Popup shows runtime unavailable:** Always open the popup from the Chrome Extensions toolbar icon rather than opening `popup/popup.html` directly as a local file.
