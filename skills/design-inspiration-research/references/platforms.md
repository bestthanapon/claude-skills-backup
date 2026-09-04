# Platform Search Reference

Platform-specific search strategies, known limitations, and fallback approaches.

---

## Dribbble

**Public access**: Yes — individual shot pages are publicly viewable, but **all pages are JavaScript-rendered**. `WebFetch` will return near-empty content on both search results and shot pages.

**Do NOT attempt**: `WebFetch` directly on `dribbble.com` URLs — it will always return empty. Skip this step entirely.

**Fallback strategy (in order of preference)**:

1. **Google Image Search** — most reliable for getting Dribbble CDN image URLs directly:
   ```
   "[topic]" UI design site:dribbble.com
   "[topic]" app design dribbble
   ```
   Google indexes Dribbble shot images; the search result's `og:image` metadata often contains the `cdn.dribbble.com` URL directly. Extract image URLs and shot URLs from search results.

2. **Claude in Chrome** (if available) — navigate to `dribbble.com/search/[topic]`, take a screenshot of the results page, then visit individual shots for full-resolution images:
   ```
   mcp__Claude_in_Chrome__navigate → dribbble.com/search/[topic]
   mcp__Claude_in_Chrome__get_page_text → extract shot URLs
   mcp__Claude_in_Chrome__navigate → individual shot URL
   mcp__Claude_in_Chrome__screenshot → capture image
   ```

3. **Design article aggregators** — search for articles that curate Dribbble shots:
   ```
   "[topic]" UI design inspiration dribbble picks 2024
   best "[topic]" dribbble shots
   ```
   These often have embedded `cdn.dribbble.com` image URLs accessible via WebFetch.

**Dribbble CDN URL pattern**: `https://cdn.dribbble.com/userupload/.../file.png`  
These URLs embed directly in Notion image blocks without issues.

**Typical fields available**: title, designer name, tags, shot URL

---

## Behance

**Public access**: Yes — all projects are publicly viewable without login.

**Search queries**:
```
site:behance.net "[topic]" UI app design
behance.net "[topic]" mobile app case study
```

**Image extraction**:
- Behance project cover images are in `<meta property="og:image">` — reliably extractable via WebFetch
- Full project images require JavaScript; use og:image as the representative cover

**Typical fields available**: project title, designer/team name, tags, tools used, project URL, description (in meta tags)

**Limitations**:
- Full project content requires JavaScript rendering
- og:image is reliable and sufficient for inventory purposes

---

## Mobbin

**Public access**: Heavily gated — Mobbin requires login for almost everything. Direct `WebFetch` on mobbin.com returns near-empty content.

**Strategy 1 — Check for API token (best quality)**:
Before searching, check if the user has set a `MOBBIN_API_TOKEN` environment variable or mentioned a Mobbin account. If available:
```
WebFetch: https://api.mobbin.com/v1/search?q=[topic]&limit=10
Header: Authorization: Bearer {MOBBIN_API_TOKEN}
```
The Mobbin API returns structured results with screenshot URLs, app names, screen types, and pattern tags.

**Strategy 2 — Google Images cache (most reliable without token)**:
Google indexes and caches Mobbin screenshots. Search for real app UI screenshots tagged with Mobbin:
```
WebSearch: mobbin "[topic]" app UI screenshot
WebSearch: "[topic]" app screen mobbin.com filetype:png
WebSearch: site:mobbin.com "[topic]"
```
Extract any `cdn.mobbin.com` or cached image URLs from search results. These embed in Notion.

**Strategy 3 — Real app screenshots via Google (equivalent content)**:
Mobbin's value is real app screenshots. If the above yield nothing, replicate with:
```
WebSearch: "[app name]" "[topic]" screen iOS app screenshot 2024
WebSearch: "[topic]" mobile app real UI screenshot [category]
```
Find screenshots from product websites, App Store listings, or tech blogs. These are identical in value to Mobbin results.

**What Mobbin uniquely provides** (preserve these when possible):
- Real app screenshots (not designer concepts) organized by screen type
- Pattern tags: "empty state", "skeleton loading", "onboarding", "paywall", "settings"
- App category + OS (iOS/Android) metadata

**If all Mobbin strategies yield nothing**: state this clearly in the delivery. Add 2–3 extra Behance or Google Images results instead, and note that they substitute for Mobbin.

---

## Google Images

**Use as**: primary fallback and supplement for all platforms.

**Search queries**:
```
"[topic]" app design UI inspiration
"[topic]" mobile app UI 2024
"[topic]" web app dashboard design
```

**Image extraction**:
- Google Image search results include direct image URLs in structured data
- Use WebSearch and extract image URLs from results
- Source URL = the page the image was found on

**Note**: Image hosting on third-party sites (Pinterest, Medium, etc.) may not embed reliably in Notion. Prefer images from official platform CDNs when possible.

---

## Other Design Platforms (opportunistic)

If search results surface these, include them:

| Platform | Notes |
|----------|-------|
| **Muzli** (medium.muzli.com) | Design news aggregator, good og:images |
| **Awwwards** | Award-winning web design, public access |
| **Lapa.ninja** | Landing page inspiration, public |
| **Screenlane** | Mobile UI screenshots, some public |
| **Pinterest** | Often has aggregated UI screenshots; image URLs are usually embeddable |

---

## Notion Image Embedding Notes

Notion image blocks accept external URLs. Known CDN domains that work well:
- `cdn.dribbble.com` ✅
- `mir-s3-cdn-cf.behance.net` ✅
- `images.unsplash.com` ✅
- `i.pinimg.com` (Pinterest CDN) ✅

If a URL doesn't embed (Notion shows broken image), include the source URL as a link instead so the user can visit it directly.
