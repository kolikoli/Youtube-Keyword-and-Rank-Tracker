# Privacy Policy for YT Keyword & Rank Tracker

**Last updated:** 2026-12-10

YT Keyword & Rank Tracker ("the Extension") — an All in One AI Powered YouTube Suite — is designed to help creators analyze YouTube search keywords, track search rankings, optimize video titles and descriptions, generate hashtags and tags, and craft thumbnail prompts while keeping all personal settings and cached data locally on your device.

## What Data the Extension Processes

The Extension processes only the data required to provide its YouTube SEO features:

1. **API Keys (User-Provided):** Your YouTube Data API v3 key and optional Gemini API key entered voluntarily in Settings so the Extension can query Google's official APIs on your behalf.
2. **Search Keywords, Video Identifiers, and Thumbnail Concepts:**
   - The active `search_query` parameter when you visit `https://www.youtube.com/results` (only while YouTube Search Analysis is switched ON).
   - Video URLs/IDs, channel handles/IDs, and keywords you manually enter in the Rank, Optimize, or Tags tabs.
   - Video titles or thumbnail concepts you explicitly submit in the Thumb tab.
3. **Locally Cached Analysis Results & Preferences:** Opportunity scores, aggregate video/channel metrics, recent rank checks (up to 10), your most recent video SEO audit, your most recent generated hashtags/tags, your most recent crafted thumbnail prompts, and your YouTube Search Analysis ON/OFF switch state.

The Extension does **not** collect personally identifiable information, health information, financial/payment card details, personal communications, location data, general browsing history outside YouTube search/video pages you actively inspect, or analytics/telemetry.

## How Data Is Stored

All stored settings and cached results are kept **exclusively on your device** in `chrome.storage.local`. The Extension does not use `chrome.storage.sync`, does not operate a developer-hosted user tracking database, and does not set cookies.

## How Data Is Used and Transmitted

Data is transmitted off your device **only** to fulfill actions you initiate:

- **Google YouTube Data API v3 (`https://www.googleapis.com/youtube/v3/*`):** Receives your user-supplied API key along with your search query, video ID, or channel handle/ID to retrieve public video statistics, channel statistics, and search rankings.
- **Google Suggest / YouTube Autocomplete (`https://suggestqueries.google.com/complete/search`):** Receives your search keyword (and optional `a–z` suffixes when you click "Expand A–Z") to retrieve public YouTube autocomplete suggestions.
- **Google Gemini API (`https://generativelanguage.googleapis.com/*`):** Used only when you configure an optional free Gemini API key and run Optimize or the Thumbnail Prompt Architect; receives your Gemini API key along with your video metadata or thumbnail text concept to craft SEO coaching and high-CTR prompts for `gemini.google.com`.
- **Optional Support Creator Checkout (PayPal):** If you voluntarily click "Support Creator," the Extension opens PayPal's official hosted checkout page (`paypal.com`) in a new browser tab. Payment processing is handled exclusively by PayPal; the Extension never accesses or stores payment or financial information.

## Third-Party Services

- **Google / YouTube Data API v3 & Google Suggest:** Subject to the [Google Privacy Policy](https://policies.google.com/privacy) and [YouTube Terms of Service](https://www.youtube.com/t/terms).
- **PayPal (Optional Voluntary Tips Only):** Subject to the [PayPal Privacy Statement](https://www.paypal.com/us/legalhub/privacy-full).

## Data Sharing

We do **not** sell, rent, trade, or share user data with any third parties, advertisers, or data brokers.

## Data Retention and User Controls

- Cached keyword analyses are retained locally in `chrome.storage.local` (24-hour cache freshness, capped at 200 entries), and rank check history is capped at the 10 most recent checks.
- You can delete individual saved keywords, click **Clear All** in the Saved tab (or **Clear Cache** in Settings) to erase all cached keyword analyses, click **Clear** in Rank History, click **Remove** in Settings to delete your stored YouTube or Gemini API keys, export your saved keywords as CSV, or uninstall the Extension at any time to remove all local storage immediately.

## Changes to This Policy

If our data handling practices change, we will update this Privacy Policy and revise the "Last updated" date at the top of this page.

## Contact

For privacy questions or support requests, please contact: **kawshalya.biz@gmail.com**
