# Pulse — Customer Review Intelligence Dashboard

A premium, glassmorphic dashboard that turns thousands of scattered customer reviews into a 10-second read for an ecommerce brand owner — what customers love, what they don't, and what to fix first.

---

## The Problem

Ecommerce brand owners selling across Amazon, Flipkart, Myntra, and their own website receive thousands of customer reviews every month. In practice this creates a few recurring pains:

- **Volume makes manual reading impossible.** No founder or support team has time to read every review across four different platforms every month.
- **Feedback lives in silos.** Each marketplace has its own seller dashboard with its own review view — there's no single place to see the whole picture.
- **Signal gets lost in noise.** Buried inside thousands of reviews are a handful of recurring issues (late delivery, sizing problems, packaging damage) that matter far more than the rest, but they're hard to spot by skimming.
- **No sense of direction or urgency.** Even when an owner senses "ratings feel worse lately," they have no quick way to confirm it, see *why*, or know *which* issue to fix first.

The result: real product and service issues go unaddressed for months simply because nobody had the bandwidth to notice the pattern.

## What Pulse Does

Pulse is a single dashboard that ingests reviews from every channel and answers the three questions a brand owner actually cares about, at a glance:

1. **What do customers like?**
2. **What do customers dislike?**
3. **What's the most common (and most urgent) issue right now?**

Instead of a wall of review text, it surfaces sentiment, trends, and rankings — and includes a built-in AI assistant for anyone who wants to ask a direct question instead of reading charts.

## Goals

- **Cut time-to-insight from hours to seconds.** Replace manual review-reading with a glanceable summary view.
- **Make outliers and trends visually obvious.** A single Brand Pulse Score, a sentiment split, and a trend line should communicate more than a spreadsheet of raw ratings.
- **Prioritize action, not just data.** The dashboard doesn't just show what complaints exist — it tells the owner which one is worth fixing first, based on volume and growth.
- **Unify every platform in one view.** Amazon, Flipkart, Myntra, and the brand's own website are filterable side by side instead of in four separate tabs.
- **Feel like a real product, not a spreadsheet.** A premium, modern interface (glassmorphism, considered typography, smooth motion) so the owner actually wants to open it.
- **Stay lightweight.** No installation, no backend setup, no build step — a single file that opens in any browser.

## Key Features

### Brand Pulse Score
A composite "health score" (0–100) blending sentiment mix and average rating into one number, shown as an animated radial gauge with a period-over-period delta.

### KPI Overview
Four headline metrics — total reviews, average rating, positive sentiment %, and issues flagged — each with a trend arrow vs. the previous period and a 7-day sparkline.

### Platform Breakdown
Review volume and average star rating per platform (Amazon, Flipkart, Myntra, Website), so the owner can immediately see which channel needs the most attention.

### Sentiment Split
A donut chart breaking every review down into positive / neutral / negative, with exact counts.

### Top Complaints & Top Praises
Ranked lists of the most frequently mentioned issues (e.g. "Late delivery," "Size runs small") and the most frequently praised qualities (e.g. "Fast shipping," "Great fabric quality"), with mention counts and share of feedback.

### Review Volume & Sentiment Trend
A combined bar-and-line chart showing daily review volume against daily positive-sentiment percentage, so spikes and slow declines are both visible.

### Recent Reviews Feed
A live, searchable feed of individual reviews with platform badge, star rating, sentiment tag, and timestamp — for when the owner wants to read the actual words behind the numbers.

### Filters Everywhere
A global date-range selector (7D / 30D / 90D / All) and platform chips that drive every chart, list, and KPI on the page in sync.

### Pulse AI — Ask Anything
A built-in conversational assistant with one-tap suggested questions:
- *"Why are ratings dropping?"*
- *"What are the top complaints on Amazon?"*
- *"Summarize all negative reviews."*
- *"Which issue should be fixed first?"*

Answers are generated from the same underlying review data and current dashboard filters — comparing periods, ranking complaint tags, and reasoning about which issue has both the highest volume and the fastest growth — then delivered in a real chat interface with a typing indicator.

### Collapsible Sidebar
A Linear/Notion/Stripe-style icon-only collapse mode: smooth width animation, floating tooltips on hover when collapsed, and the state is remembered across visits.

### Fully Responsive
Sidebar navigation on desktop, a bottom tab bar on mobile, and every card/grid reflows cleanly down to phone width.

### Premium Glassmorphic Design
Frosted-glass cards, ambient gradient backdrops, a deliberate type system (Space Grotesk for headings, Inter for body copy, JetBrains Mono for numbers), and a color system where platform brand colors (Amazon orange, Flipkart blue, Myntra pink) are used for instant recognition, while sentiment uses a consistent green/amber/coral language throughout.

## About the Data

This build ships with a realistic **synthetic** dataset (seeded, so it's consistent every time you open it) rather than a live data connection:

- ~90 days of history, roughly 790 reviews, distributed across all four platforms.
- Each platform has its own realistic "personality" — Myntra skews toward sizing and color complaints, the marketplaces skew toward delivery and packaging issues, and the owned website skews most positive, mirroring how these patterns tend to play out in real D2C brands.
- Pulse AI's answers are computed locally from this same dataset and the dashboard's active filters — there is no external API call, so it works fully offline once the page and its fonts/chart library have loaded.

To go from demo to production, the data-generation layer is the only piece that needs replacing: swap the synthetic generator for real ingestion from the Amazon/Flipkart/Myntra seller APIs and the brand's own storefront, feeding the same review object shape (`platform`, `rating`, `sentiment`, `tag`, `date`, `text`) into the existing dashboard logic.

## Tech Stack

- **HTML, CSS, and vanilla JavaScript** — no framework, no build step, single self-contained file.
- **Chart.js** (via CDN) for the sentiment donut and trend chart.
- **Google Fonts** — Space Grotesk, Inter, JetBrains Mono.

## Getting Started

1. Open `pulse-dashboard.html` in any modern browser (Chrome, Edge, Safari, Firefox).
2. An internet connection is needed on first load to fetch the Chart.js library and Google Fonts from their CDNs — everything else runs locally in the browser.
3. No installation, server, or account required.

## Project Structure

```
pulse-dashboard.html   # entire app: markup, styles, and logic in one file
README.md              # this file
```

## Roadmap Ideas

- Real review ingestion from marketplace and storefront APIs in place of the synthetic dataset.
- Persisted chat history and richer free-text understanding for Pulse AI (optionally backed by a real LLM).
- Multi-user accounts and role-based access for larger teams.
- Real CSV/PDF export (currently a UI-level action) and scheduled email digests.
- Per-product (not just per-platform) breakdowns once SKU-level review data is available.

## Disclaimer

This is a demo/prototype build. All review content and metrics are synthetically generated for illustration and are not real customer data.