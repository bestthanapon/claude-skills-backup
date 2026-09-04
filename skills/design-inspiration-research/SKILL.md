---
name: design-inspiration-research
description: >
  Research design inspiration for any website, app, or UI feature from multiple
  platforms (Mobbin, Dribbble, Behance, Google Images) and create a Notion page
  inventory complete with screenshots/images, source URLs, platform tags, UX/UI
  principle analysis, and AI-generated notes — then sync discovered principles
  to a Notion UX/UI Theory Knowledge Base. Trigger this skill whenever the user
  mentions finding inspiration, UI references, design examples, creating an
  inspiration board, "ดู reference", "หา inspiration", "research UI สำหรับ",
  "หา use case", "ขอตัวอย่าง UI", or wants to see how other apps handle a
  specific feature, screen, or flow. Even when the user doesn't name a specific
  platform, trigger if they want to gather design examples for a project.
compatibility: "Requires: WebSearch, WebFetch, Notion MCP (mcp__4b18ff76-af70-44d7-9b6f-814b4c57b111). Optional: Claude in Chrome MCP for screenshots."
---

# Design Inspiration Research Skill

You are conducting a structured design research session. The goal is to surface real-world design examples from multiple platforms, analyze the UX/UI principles behind them, and deliver a well-organized Notion inventory the user can actually reference.

## Step 1: Understand the Request

Extract from the user's message:
- **Topic** — what are they designing? (e.g., "food delivery app", "checkout flow", "onboarding for fintech")
- **Quantity** — default to 3–5 items per platform unless they ask for more or fewer
- **Platform focus** — if they name specific platforms, prioritize those; otherwise cover all

If the topic is too vague to search effectively, ask one short clarifying question before proceeding.

## Step 2: Search All Platforms in Parallel

Use `WebSearch` and `WebFetch` to gather results. **Read `references/platforms.md` before searching** — it contains critical per-platform strategies and known failure modes to avoid wasting tool calls.

Key constraints to know upfront:
- **Dribbble**: never use `WebFetch` directly — always go through Google search or Claude in Chrome. See `references/platforms.md` for the 3-step fallback chain.
- **Mobbin**: requires login. Check for `MOBBIN_API_TOKEN` first, then use Google Images cache, then substitute with real app screenshots. See `references/platforms.md`.
- **Behance**: `WebFetch` works well — `og:image` in meta tags gives reliable cover image URLs.

For each platform, collect 3–5 items. Per item, extract:
- **Image URL** — direct CDN URL preferred (embeds in Notion without uploading)
- **Title / App name**
- **Source URL** — the page on the platform
- **Any existing tags or descriptions** the platform provides (Mobbin pattern tags, Behance project descriptions, etc.)

If Claude in Chrome is available (`mcp__Claude_in_Chrome__navigate`, `mcp__Claude_in_Chrome__get_page_text`), prefer it for Dribbble over all other fallbacks — it gives the most accurate results.

## Step 3: UX/UI Principle Analysis

For each collected design item, identify which UX/UI principles it demonstrates. Read `references/ux-principles.md` for the principle reference library.

Think through:
- What layout or visual patterns are being used? (Grid, hierarchy, whitespace)
- What cognitive principles explain why it works? (Gestalt, mental models, progressive disclosure)
- Are there interaction or usability heuristics at play? (Feedback, affordances, error prevention)
- If the platform already tagged the pattern (e.g., "skeleton screen", "pull-to-refresh"), use that as a starting point and layer in the underlying principle

Write 2–3 sentences per item that explain *why* the design is interesting and *which principles* it applies. Be specific — "uses Gestalt proximity to group related actions" is more useful than "clean layout".

## Step 4: Sync UX/UI Knowledge Base in Notion

Before creating the inspiration page, check whether a "UX/UI Theory Library" database exists in Notion:

```
Use: notion-search with query "UX/UI Theory Library"
```

If it exists, search for each principle you identified to see if it already has an entry. If a principle is missing, create a new page in the database with:
- **Name**: principle name (e.g., "Gestalt: Proximity")
- **Category**: Gestalt / Heuristics / Cognitive Laws / Design Patterns
- **Description**: clear 2–3 sentence explanation
- **When to apply**: practical guidance
- **Example in the wild**: reference the current design item as an example

If the "UX/UI Theory Library" database doesn't exist yet, create it with these properties, then populate it.

## Step 5: Build the Notion Inspiration Page

Create a new Notion page using `notion-create-pages` with this structure:

```
# [Topic] Design Inspiration
> Research date: [today] | Sources: [list of platforms searched]

## Summary
[2–3 sentences: what you found, what themes emerged, key UX principles seen across the work]

## UX/UI Principles Spotted
[Bulleted list of principles encountered in this research, each linked to its Knowledge Base page]

---

## [Platform Name] (e.g., Dribbble)

### [Design Title]
[image block using CDN URL or uploaded screenshot]
**Source**: [URL]
**Platform**: Dribbble
**Principles**: Gestalt: Proximity · Visual Hierarchy
**Notes**: [Your 2–3 sentence analysis]

### [Next item...]

---

## Behance

[same structure...]

---

## Mobbin

[same structure...]

---

## Other Sources

[same structure...]
```

Use Notion's image blocks for images when you have a direct URL. If an image URL isn't embeddable in Notion (some CDNs block external embeds), note the source URL so the user can visit it directly.

## Delivery

After creating the Notion page, tell the user:
- The Notion page link
- How many items were found per platform
- Which UX/UI principles were most prominent in this research
- Whether any new entries were added to the Theory Knowledge Base

If fewer results were found than expected for a platform (e.g., Mobbin required login), briefly explain why and what you did instead.
