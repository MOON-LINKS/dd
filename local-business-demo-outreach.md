---
name: local-business-demo-outreach
description: End-to-end, automatable playbook for finding local businesses, extracting their real products, generating a personalised demo website (WordPress or static) with limited-use mechanics, sending designed outreach at the best local time, and handing warm leads to a sales team. Use when asked to plan, build, or run a "scrape leads → demo site → outreach → sales follow-up" pipeline for any agency, freelancer, or SaaS.
version: 1.0 (December 2026)
---

# Local-Business Demo Outreach Pipeline

A vendor-neutral playbook. It lists every step, the decisions inside each step, and the tool options for each, so an implementer (human or AI agent) can pick the best fit for budget, region and volume.

> **How an AI agent should use this file**
> 1. Read Sections 1–3 first (overview, lead record schema, operating rules).
> 2. Run steps in order. Each step names its **inputs**, **outputs**, **options**, **tools**, and **quality checks**.
> 3. Never skip the **Compliance gate** (Section 15) before any message is sent.
> 4. Prices, limits and terms change often. Anything marked ⚠️ must be re-checked against the vendor's current page before you rely on it.
> 5. Ask the human before any step that spends money or credits, sends a message, or publishes a page.

---

## Contents

- [Pipeline overview](#1-pipeline-overview)
- [The lead record (data model)](#2-the-lead-record-data-model)
- [Operating rules for agents](#3-operating-rules-for-agents)
- [Step 1 — Lead discovery](#step-1--lead-discovery)
- [Step 2 — Cleaning, de-duplication, validation](#step-2--cleaning-de-duplication-validation)
- [Step 3 — Enrichment: contact channels and signals](#step-3--enrichment-contact-channels-and-signals)
- [Step 4 — Lead scoring and segmentation](#step-4--lead-scoring-and-segmentation)
- [Step 5 — Extracting their real products and brand](#step-5--extracting-their-real-products-and-brand)
- [Step 6 — Generating the demo website](#step-6--generating-the-demo-website)
- [Step 7 — Hosting the demo for free (or near-free)](#step-7--hosting-the-demo-for-free-or-near-free)
- [Step 8 — "Limited usage" demo mechanics and the upsell ladder](#step-8--limited-usage-demo-mechanics-and-the-upsell-ladder)
- [Step 9 — Designing the outreach message](#step-9--designing-the-outreach-message)
- [Step 10 — Send-time scheduling (best time of day)](#step-10--send-time-scheduling-best-time-of-day)
- [Step 11 — Sending infrastructure and deliverability](#step-11--sending-infrastructure-and-deliverability)
- [Step 12 — Tracking engagement and hot-lead alerts](#step-12--tracking-engagement-and-hot-lead-alerts)
- [Step 13 — Sales hand-off and follow-up cadence](#step-13--sales-hand-off-and-follow-up-cadence)
- [Step 14 — Orchestration and automation](#step-14--orchestration-and-automation)
- [Compliance, platform terms and ethics gate](#15-compliance-platform-terms-and-ethics-gate)
- [KPIs, testing and iteration](#16-kpis-testing-and-iteration)
- [Quick-pick stacks by budget](#17-quick-pick-stacks-by-budget)
- [Appendix A — Prompt templates for each step](#appendix-a--prompt-templates-for-each-step)
- [Appendix B — Code and config snippets](#appendix-b--code-and-config-snippets)
- [Appendix C — Reference links](#appendix-c--reference-links)

---

## 1. Pipeline overview

```
 ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐
 │ 1 Discover │──▶│ 2 Clean &  │──▶│ 3 Enrich   │──▶│ 4 Score &  │
 │   leads    │   │   validate │   │  channels  │   │   segment  │
 └────────────┘   └────────────┘   └────────────┘   └─────┬──────┘
                                                          │ top-N leads only
 ┌────────────┐   ┌────────────┐   ┌────────────┐   ┌─────▼──────┐
 │ 8 Limited- │◀──│ 7 Host the │◀──│ 6 Generate │◀──│ 5 Extract  │
 │  use + CTA │   │   demo     │   │  demo site │   │  products  │
 └─────┬──────┘   └────────────┘   └────────────┘   └────────────┘
       │
 ┌─────▼──────┐   ┌────────────┐   ┌────────────┐   ┌────────────┐
 │ 9 Design   │──▶│ 10 Schedule│──▶│ 11 Send    │──▶│ 12 Track   │
 │  message   │   │  send time │   │ (gated)    │   │ engagement │
 └────────────┘   └────────────┘   └────────────┘   └─────┬──────┘
                                                          │ hot-lead alert
                                                   ┌──────▼─────┐
                                                   │ 13 Sales   │
                                                   │ follow-up  │
                                                   └────────────┘
```

**Design principles**

- **Demo before pitch.** The message's job is to get one click on a demo built for *them*. The demo does the selling.
- **Build demos only for qualified leads.** Generating a site for every scraped business wastes money and looks like spam. Score first (Step 4), build for the top tier, and use a lighter generic preview for the rest.
- **One source of truth.** Every step reads and writes the same lead record (Section 2), keyed by a stable ID (e.g. Google `place_id`).
- **Idempotent steps.** Every step can be re-run without duplicating messages, sites or charges. Store status flags and never send twice to the same lead in the same campaign.
- **Human-in-the-loop at the money and message gates.** Spending, publishing and sending are approved in batches.

---

## 2. The lead record (data model)

Use one table (sheet, Airtable base, or database). Recommended fields:

| Group | Field | Type | Source step | Notes |
|---|---|---|---|---|
| Identity | `lead_id` | string | 1 | Use the maps `place_id` when available |
| | `name`, `category`, `google_categories[]` | string / list | 1 | Keep the raw category list |
| | `address`, `town`, `region`, `country`, `lat`, `lng` | mixed | 1 | |
| | `timezone` | IANA tz | 1/2 | e.g. `Asia/Beirut`; needed for scheduling |
| | `business_status` | enum | 1 | Keep only `operational` |
| Contact | `phone_e164`, `phone_type` | string / enum | 2 | `mobile` / `fixed` from a phone library |
| | `email`, `email_source`, `email_verified` | string / enum / bool | 3 | Source URL is your proof it was published |
| | `website`, `has_real_website` | string / bool | 1/3 | Facebook/Instagram links are **not** a website |
| | `facebook`, `instagram`, `tiktok`, `whatsapp_link` | string | 3 | |
| Signals | `rating`, `review_count` | number | 1 | |
| | `opening_hours` | object | 1 | Drives send-time scheduling |
| | `website_audit` (speed, mobile, SSL, last update) | object | 3 | |
| | `lead_score`, `tier` | number / enum | 4 | |
| Content | `products[]` (name, price, image_url, source_url) | list | 5 | |
| | `brand` (logo_url, colours, fonts, tagline) | object | 5 | |
| Demo | `demo_url`, `demo_type`, `demo_expires_at`, `demo_token` | mixed | 6–8 | |
| Outreach | `channel`, `variant`, `scheduled_at`, `sent_at`, `message_id` | mixed | 9–11 | |
| | `opened_at`, `clicked_at`, `demo_views`, `replied_at` | datetime / int | 12 | |
| | `unsubscribed`, `do_not_contact`, `consent_basis` | bool / string | 11/17 | Suppression always wins |
| Sales | `owner`, `stage`, `next_action_at`, `notes`, `deal_value` | mixed | 13 | |

**Stages** (suggested): `new → qualified → demo_built → scheduled → sent → engaged → contacted_by_sales → meeting → won / lost / do_not_contact`.

---

## 3. Operating rules for agents

1. **Never guess data.** Missing values stay blank. Record the source URL for every email, product and image.
2. **Process data with code**, not by hand: save raw API responses to files, then transform with scripts so results are reproducible.
3. **Check costs before running.** Estimate `calls × price`, show the human, wait for approval, enforce a hard credit cap, and stop cleanly when credits run out.
4. **Batch and checkpoint.** Save after every batch so a crash or credit stop never loses work.
5. **Suppression list first.** Before every send, filter out `unsubscribed`, `do_not_contact`, bounced, and competitors/existing customers.
6. **Sample before scale.** Generate 3–5 demos and messages, get human approval, then scale.
7. **Respect platform terms.** If a source or channel forbids an action (Section 15), choose a compliant alternative instead of working around it.

---

## Step 1 — Lead discovery

**Goal:** a list of local businesses by category × area with name, category, address, coordinates, phone, website, rating, review count, opening hours and operating status.

**Inputs:** category list, area list (towns with centre coordinates and a search radius), country code.
**Output:** raw result files + a normalised lead table.

### Options

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Official maps API** (Google Places API (New), Text Search / Nearby Search) | Query "category in town" with a location bias | Compliant, stable, structured | Per-request cost after free monthly usage ⚠️; strict caching/storage rules (Section 15) |
| **B. Managed maps-data providers** | A vendor runs the search and returns structured records | Fast, includes hours, status, phones | Terms of the underlying source may still apply; cost per page/record |
| **C. Business directories / open data** | Chambers of commerce, ministry registries, Yellow Pages, OpenStreetMap | Often free; OSM is openly licensed (ODbL) | Patchy coverage; OSM rarely has phones for small shops |
| **D. Social / marketplace discovery** | Instagram/Facebook pages, delivery apps, marketplaces | Finds businesses with no website | Scraping usually violates those platforms' terms; prefer official APIs or manual research |

### Tools

| Category | Tools (examples) |
|---|---|
| Official API | Google Maps Platform — Places API (New); Apple Maps Server API; HERE Places; TomTom Search; Foursquare Places API |
| Managed maps data | Firecrawl (maps business search), Outscraper, Apify Google Maps actors, SerpApi (Google Maps engine), DataForSEO (Business Data), Bright Data datasets, Scrap.io |
| Open data | OpenStreetMap via Overpass API, Overture Maps (places), national business registries |
| B2B databases (larger companies) | Apollo, ZoomInfo, Crunchbase, Clay (aggregator), Explorium / Vibe Prospecting |

### How to search well

- **Grid by area, not by country.** Query each category × town with the town's centre point and a radius filter; assign each result to the **nearest** town centre to handle overlaps.
- **Paginate** while the provider says there are more results, but **stop a search when a page adds no new in-area results** (saves credits).
- **Store `place_id`** (or equivalent) and de-duplicate by it.
- **Keep the raw category list.** You need it for Step 2's category validation.
- **Estimate cost first:** `categories × areas × expected pages × price per page`. Run a 2-search pilot to confirm the response format.

### Quality checks
- Query text in each response matches the intended category × area (catches mapping bugs).
- Share of results dropped as "outside area" per area (a high share means the centre or radius is wrong).
- Spot-check 10 random rows against the live maps listing.

---

## Step 2 — Cleaning, de-duplication, validation

**Goal:** an accurate, sales-ready table.

| Task | Method | Tools |
|---|---|---|
| Keep open businesses only | Filter `business_status == operational` | Code (Python/pandas, SQL) |
| De-duplicate | By `place_id`; then fuzzy-match name + phone across sources | pandas, `rapidfuzz`, Dedupe.io, OpenRefine |
| One business, one tab | Assign each business to the category matching its **primary** provider category; use precedence rules (e.g. "dental" before "clinic", "hospital" anywhere → Hospitals) | Rule table in code |
| Drop off-category results | If none of a place's categories match any target category → drop and log | Code |
| Phone validation and formatting | Parse with the country as default; keep valid numbers; format in international form; tag mobile vs fixed | `libphonenumber` (Python `phonenumbers`, JS `libphonenumber-js`) |
| Phone line type / WhatsApp presence | Optional carrier lookup | Twilio Lookup, Vonage Number Insight, Telesign (⚠️ paid) |
| Website vs social | If the "website" host is facebook.com / instagram.com / fb.me / linktr.ee etc., set `has_real_website = false` and move the link to a social field | Code |
| Address normalisation | Optional geocode/standardise | Google Address Validation, Nominatim, Mapbox |
| Time zone | From coordinates | `timezonefinder` (Python), Google Time Zone API |

**Never fill gaps by guessing.** If two sources disagree, keep the provider value and flag for review.

---

## Step 3 — Enrichment: contact channels and signals

**Goal:** know *how* to reach each lead and *why* they need you.

### 3a. Find a published email

Maps data usually has **no email**. Options, in order of reliability:

| Option | How | Tools |
|---|---|---|
| Their own website | Crawl home, contact, about, footer, `mailto:` links, legal pages | Firecrawl (scrape/crawl/extract), Apify Website Content Crawler, Jina Reader, ScrapingBee, Crawl4AI, Scrapy + Playwright |
| Their social "About" | Business pages often list an email | Manual or official APIs; automated scraping of Meta platforms breaches Meta's terms |
| Email-finder databases | Domain → role/person emails | Hunter, Snov.io, Apollo, Prospeo, Findymail, Dropcontact, Skrapp |
| Pattern guess + verify | `info@domain`, `contact@domain` | Only if verified, and treat as lower confidence |

**Always verify before sending** (avoids bounces that damage your domain): NeverBounce, ZeroBounce, MillionVerifier, Bouncer, Reoon, Kickbox, Emailable.

Store `email_source` (the URL where it was published) and `email_verified`.

### 3b. Choose the channel per lead

| Situation | Primary channel | Why |
|---|---|---|
| Verified business email | Email | Cheapest, asynchronous, can carry the demo link |
| No email, mobile phone, business already chats with customers | **Phone call or visit by sales** first; WhatsApp only after they opt in (Section 11c) | WhatsApp requires prior opt-in for business-initiated messages |
| Active Instagram/Facebook page only | Manual DM from a real person (no automation) | Automated DMs breach platform terms |
| Nothing but address | Field visit, or skip | |

### 3c. Need signals (why this lead is a good fit)

| Signal | How to detect | Tools |
|---|---|---|
| No real website | From Step 2 | — |
| Slow / not mobile-friendly site | Page speed + mobile test | Google PageSpeed Insights API, Lighthouse CI, WebPageTest |
| No SSL / outdated site | HTTP check, copyright year, CMS version | `httpx`, Wappalyzer / BuiltWith (tech detection) |
| No online ordering/booking | Crawl site for order/booking widgets | Firecrawl extract, Wappalyzer |
| Strong reputation | High rating + many reviews | From Step 1 |
| Active social but weak web | Followers/post frequency (manual or official API) | Meta Graph API (own pages only), manual |

---

## Step 4 — Lead scoring and segmentation

**Goal:** spend demo-building effort where it converts.

Example points model (tune with your own win data):

| Signal | Points |
|---|---|
| No real website (social-only or none) | +30 |
| Website fails mobile/speed test | +15 |
| Rating ≥ 4.3 and reviews ≥ 50 (healthy business, can pay) | +20 |
| Category with proven demand for your offer (e.g. restaurants for menus/ordering) | +15 |
| Verified email found | +10 |
| Mobile phone present | +5 |
| Already a customer / competitor / do-not-contact | exclude |

**Tiers**
- **Tier A (top ~10–20%)**: full personalised demo with their real products.
- **Tier B**: template demo with name, logo, hours, map and categories (no product extraction).
- **Tier C**: message with a generic category showcase; build a demo only after a reply.

**Segments** drive template choice: category family (food, health, beauty, retail, services, automotive, education, hospitality), language (e.g. Arabic/English/French), and region.

---

## Step 5 — Extracting their real products and brand

**Goal:** a demo that shows *their* menu, products or services, so it feels already built for them.

### Sources (best first)

| Source | What you get | Tools | Terms note |
|---|---|---|---|
| Their website | Products, prices, images, logo, colours | Firecrawl (`extract` with a JSON schema, `branding` format), Diffbot (Product API), Apify, Crawl4AI, Playwright | Their own public content; still get permission before publishing publicly |
| Structured data on their site | `schema.org/Product`, `Menu`, `LocalBusiness` JSON-LD | `extruct` (Python), `metascraper` | — |
| E-commerce platform feeds | `/products.json` (Shopify), WooCommerce Store API | HTTP client | Public endpoints, but respect robots/terms |
| Maps listing | Photos, menu photos, categories, hours | Google Places API Place Photos (must follow attribution rules) | Photos are licensed to Google; follow display/attribution terms |
| Menu photos / PDFs | OCR → structured items | Claude/GPT/Gemini vision models, Google Cloud Vision, AWS Textract, Azure Document Intelligence | — |
| Delivery apps / marketplaces | Full menus with prices | Manual research | Automated scraping usually breaches those apps' terms |
| Instagram/Facebook posts | Product photos, captions | Official Graph API only works for pages you manage; otherwise manual with permission | Automated scraping breaches Meta terms |

### Product extraction schema (example)

```json
{
  "business_name": "string",
  "currency": "string|null",
  "products": [
    {"name": "string", "description": "string|null", "price": "number|null",
     "category": "string|null", "image_url": "string|null", "source_url": "string"}
  ],
  "brand": {"logo_url": "string|null", "primary_colors": ["#RRGGBB"],
            "fonts": ["string"], "tagline": "string|null"}
}
```

### Image handling

| Need | Tools |
|---|---|
| Background removal / clean product shots | remove.bg, Photoroom API, Clipdrop, `rembg` (open source) |
| Upscale / enhance | Real-ESRGAN (open source), Magnific, Topaz, Let's Enhance |
| Placeholder when no real photo | Licensed stock (Unsplash, Pexels, Freepik) or AI-generated generic images, clearly not presented as their real products |
| Colour palette from logo | `colorthief`, `node-vibrant`, Firecrawl branding |

**Rules:** keep `source_url` for every product and image; don't invent prices; mark AI-generated imagery as illustrative; never put a third party's photos on a public page without permission.

---

## Step 6 — Generating the demo website

**Goal:** a fast, attractive, category-appropriate site for each Tier A/B lead, generated from the lead record.

### 6a. Choose the build approach

| Approach | Description | Best for | Tools |
|---|---|---|---|
| **WordPress, cloned from a master template** | Build one WP template per category; clone it per lead and inject content via WP-CLI / REST API | When you will sell and run WordPress sites | WordPress + WP-CLI, WP REST API, block themes (Twenty Twenty-Five, Kadence, Astra, GeneratePress, Blocksy), builders (Elementor, Bricks, Spectra), WooCommerce for shops |
| **WordPress Playground blueprint** | A JSON blueprint installs theme, plugins and content; the link boots WordPress **inside the visitor's browser** | Zero-hosting, truly "WordPress" demos, naturally temporary | WordPress Playground + Blueprints |
| **WordPress → static export** | Build in WP, export to static HTML, host on a static host | Free hosting at scale, fast pages | Simply Static, WP2Static, Staatic |
| **Headless WordPress** | WP as content backend, Next.js/Astro frontend | Production builds for paying clients | WPGraphQL, Faust.js, Next.js, Astro |
| **Static site generator (no WP)** | Template + JSON → HTML per lead | Highest scale, lowest cost; offer WP on purchase | Astro, Next.js (static export), Eleventy, Hugo, plain HTML + Tailwind |
| **AI site builders** | Prompt → site | Quick one-offs | Wix (AI + MCP), 10Web, ZipWP, Hostinger AI builder, Durable, Framer AI, v0, Lovable, Bolt |
| **Your own SaaS** | Create a demo workspace in your product via API | If you already sell a site/menu/store builder | Your product's API |

### 6b. Category templates (what each demo must show)

| Category family | Must-have sections | Conversion widget |
|---|---|---|
| Restaurants, cafés, bakeries | Hero with signature dish, menu with prices, hours, map, reviews | Order on WhatsApp / call, QR menu, table booking |
| Clinics, dentists, labs | Services, doctors/team, insurance accepted, hours, location | Appointment booking |
| Beauty, barbers, spas | Services + prices, gallery, staff | Online booking |
| Retail (clothing, electronics, furniture, jewellery) | Product grid, categories, store info | Catalogue + WhatsApp order / cart |
| Hotels, venues | Rooms/halls, gallery, amenities | Availability enquiry |
| Professional services (law, accounting, insurance, IT) | Services, team, credentials, case studies | Consultation request |
| Automotive (dealers, rental, repair, parts) | Inventory/services, brands, price list | Quote / booking request |
| Education (schools, nurseries, training) | Programmes, admissions, facilities | Enrolment enquiry |

### 6c. Content generation

- Text from an LLM, grounded **only** in the lead record (products, hours, categories, reviews summary). Forbid invented claims (awards, years in business, prices).
- Multilingual: generate every language the market uses; set `dir="rtl"` for Arabic/Hebrew.
- SEO basics even for demos: title, description, Open Graph image, `LocalBusiness` JSON-LD (built from verified fields only).
- Add `<meta name="robots" content="noindex">` to every demo so it never competes with the business's own listings.

### 6d. Quality checks
- Lighthouse performance and accessibility scores, mobile screenshot review.
- Automated visual check: render with Playwright and screenshot desktop + mobile.
- Content check: every price/product traced to a `source_url`.
- Branding check: logo present, contrast meets WCAG AA.

---

## Step 7 — Hosting the demo for free (or near-free)

> ⚠️ **Read before choosing Vercel.** Vercel's free **Hobby** plan is limited to **non-commercial, personal use**; commercial use requires Pro or Enterprise. Sales demos for prospects are commercial use. Plan on Vercel **Pro**, or use a host whose free tier allows commercial use.

### 7a. Hosting comparison

| Host | Runs WordPress natively? | Free tier and commercial use | Useful limits ⚠️ | Fit for demos |
|---|---|---|---|---|
| **WordPress Playground** (playground.wordpress.net or self-hosted) | Yes, in the visitor's browser (WebAssembly) | Free, open source | The public instance has no availability guarantee; self-host for reliability | Excellent for "try it" demos; each visitor gets a private, temporary instance |
| **InstaWP** | Yes (real hosted WP) | Free tier: 3 sites, 48 h each, 512 MB | Templates can auto-expire demo sites (default 4 h) | Great for short-lived personalised WP demos; paid plans for volume |
| **TasteWP** and similar sandbox hosts | Yes | Free temporary sites ⚠️ | Short expiry | Quick one-off demos |
| **Cloudflare Pages / Workers static assets** | No (static or headless only) | Free plan; static requests free and unlimited | 500 builds/month; 20,000 files per site; ~100 projects per account; 25 MiB max file | Best free host for static-exported demos; put many demos in **one** project (`/d/<slug>/`) |
| **Netlify** | No | Free tier ⚠️ | Bandwidth/build-minute caps; sites pause when exceeded | Good static alternative |
| **Vercel Pro** | No (headless/static; "ServerlessWP" template exists) | Paid per seat ⚠️ | Usage-based | Fine if you already use Next.js |
| **Vercel Hobby** | No | Free, but **non-commercial only** | — | Not allowed for sales demos |
| **GitHub Pages** | No | Free ⚠️ | Not intended as free hosting for commercial businesses | Avoid for client work |
| **Cheap WordPress hosting** | Yes | Low monthly cost | — | For converted customers' real sites |
| **Your own VPS** (Hetzner, DigitalOcean, OVH, etc.) | Yes, with WordPress multisite or containers | Low monthly cost | Ops overhead | One server can host hundreds of demos |

### 7b. Recommended patterns

1. **Zero-cost, WordPress-native:** one master blueprint per category + per-lead content file (JSON/WXR) hosted on a static host → personalised Playground link `…/?blueprint-url=<url-of-lead-blueprint.json>`.
2. **Zero-cost, fastest pages:** build in WordPress (or SSG) → static export → **one** Cloudflare Pages project with a folder per lead → `https://demos.yourdomain.com/<slug>/`.
3. **Real WP for hot leads only:** after a click or reply, spin up an InstaWP (or own-VPS) site from the category template for an interactive walkthrough.
4. **Production for buyers:** migrate to proper hosting (managed WP, or headless on Vercel Pro / Cloudflare).

### 7c. Domains and URLs
- Use a dedicated domain or subdomain for demos (e.g. `demos.youragency.com/<business-slug>`), **not** a domain that could be confused with the business.
- Unguessable slugs or a token (`/<slug>-<6 random chars>`) stop competitors from browsing all demos.
- Page title format: `<Business name> — website concept by <Your agency>`.

---

## Step 8 — "Limited usage" demo mechanics and the upsell ladder

**Goal:** create honest urgency and open the door to **more than one sale** per client.

### 8a. Limited-use mechanics (pick one or more)

| Mechanic | How to implement | Tools |
|---|---|---|
| **Time-limited link** | `demo_expires_at` stored per lead; edge function or middleware shows "This preview has ended. Reply to reactivate" after expiry | Cloudflare Workers / Pages Functions, Vercel Middleware, Netlify Edge Functions |
| **Ephemeral environment** | Playground instances vanish when the tab closes; InstaWP temporary sites auto-delete | WordPress Playground, InstaWP |
| **Feature-limited preview** | Show 2–3 pages; ordering/booking buttons open a "Available in the full version" modal | Front-end flags |
| **View-limited** | Count views per token (KV store); after N views, show the CTA wall | Cloudflare KV / D1, Upstash Redis, Supabase |
| **Watermark / ribbon** | "Concept by <agency>. Not the official site of <business>." | CSS |

Keep it honest: state the real expiry date, and reactivate on request.

### 8b. Upsell ladder (turn one sale into several)

| Tier | Offer (example) | Typical trigger |
|---|---|---|
| Entry | One-page site / digital menu / link-in-bio page | First "yes" |
| Core | Multi-page site + custom domain + Google Business Profile optimisation | Within the first month |
| Revenue features | Online ordering, booking, catalogue/e-shop, payments | When the entry product shows traffic |
| Growth | SEO content, ads management, social content, review management | Monthly retainer |
| Retention | Hosting + maintenance + updates plan | Bundled at checkout |
| Physical | QR table cards, printed menus, signage linked to the site | Restaurants, retail |
| Expansion | Second branch, second language, loyalty programme | After 3–6 months |

Build each module as a toggle in the demo template so the demo can **preview** the next tier.

---

## Step 9 — Designing the outreach message

**Goal:** a message that gets the demo clicked without hurting deliverability.

### 9a. Principles

- **First touch: light design.** Heavy image-only HTML and attachments hurt cold-email inbox placement. Use a short, mostly-text email with your logo, **one** demo screenshot (linked) and **one** button. Save the rich visuals for the demo page.
- **Personalise with facts:** their name, category, one product, their rating, and a specific improvement (e.g. "your menu isn't online"; "your site takes 9 s on mobile").
- **One call to action:** "See your demo" (link with tracking token).
- **Identify yourself fully:** real name, company, physical address, and a clear opt-out line.
- **Language:** match the business's language; consider bilingual subject lines in multilingual markets.
- **Mobile first:** most small-business owners read on phones. Single column, 14–16 px body text, ≥ 44 px tap targets.
- **Size:** keep HTML under ~100 KB (Gmail clips longer messages).
- **Dark mode safe:** transparent PNG logo with padding; avoid pure-black text on images.
- **Alt text** on every image; full live text (never text baked into images).

### 9b. Email anatomy (template)

```
Subject:  {{name}} — I built you a free website preview
Preheader: Your menu, hours and reviews in one page. Takes 10 seconds to see.

Hi {{owner_or_team}},

I noticed {{specific_observation}}.
So I put together a preview of what {{name}}'s website could look like —
with your {{products_or_services_sample}} already in it.

[ Screenshot of their demo — linked ]

[ See your preview → ]   (live until {{expiry_date}})

If you like it, we can have it live on your own domain in {{X}} days.
{{sender_name}} · {{company}} · {{phone}} · {{physical_address}}
Not interested? Reply "no" and you won't hear from us again.  |  Unsubscribe
```

### 9c. Category-specific angles

| Category | Angle |
|---|---|
| Restaurants/cafés | "Your menu online + QR table menu + WhatsApp ordering" |
| Clinics/dentists | "Let patients book without calling" |
| Beauty/barbers | "Online booking with your price list" |
| Retail | "Your catalogue online, orders via WhatsApp" |
| Professional services | "A credible site that ranks for '<service> in <town>'" |

### 9d. Tools

| Need | Tools |
|---|---|
| Responsive email code | MJML, React Email, Maizzle, Foundation for Emails |
| Visual email builders | Stripo, Beefree, Unlayer, Mailmodo, Chamaileon |
| Screenshot of the demo for the email | Playwright, Puppeteer, ScreenshotOne, Urlbox, ApiFlash |
| Rendering tests across clients | Litmus, Email on Acid, Testi@ |
| Spam/auth test | mail-tester.com, GlockApps, MXToolbox |
| Copy generation | Claude, GPT, Gemini with the lead record as the only source of facts |

---

## Step 10 — Send-time scheduling (best time of day)

**Goal:** land each message when *that* owner is likely free to look at it.

### 10a. What the data says (general B2B)

Studies disagree on day of week but broadly agree that **weekday mornings** in the **recipient's** time zone work best for cold B2B email (examples: Belkins 2026 found 8 AM–12 PM had the highest reply and meeting rates; lemlist found 8–10 AM best for replies). Treat these as starting points, not rules.

### 10b. Small-business adjustment (use the opening hours you already scraped)

Local business owners are busiest **during service**. Schedule around their hours:

| Category | Avoid | Prefer (local time) |
|---|---|---|
| Restaurants, cafés | Lunch (12:00–15:00) and dinner (19:00–22:00) rushes | Before opening or mid-afternoon lull (~15:30–17:30) |
| Bakeries | Early morning rush | Late morning / early afternoon |
| Clinics, dentists | Clinic hours peaks | Shortly before opening, or after closing |
| Retail | Evenings and weekends (peak footfall) | Weekday mornings shortly after opening |
| Offices (law, accounting, IT) | Lunch, late evening | Weekday 8:30–11:00 |
| Beauty/barbers | Evenings, weekends | Weekday late morning |

### 10c. Scheduling algorithm

```
for each lead:
    tz        = lead.timezone
    hours     = lead.opening_hours (next 7 days)
    window    = category_profile[lead.category].preferred_windows
    blocked   = category_profile[lead.category].blocked_windows
                + local weekend days + public holidays (+ religious periods, e.g. Ramadan hours)
    slot      = earliest datetime >= now in tz where:
                   slot ∈ window, slot ∉ blocked,
                   business is open or opens within 60 min (owner is around),
                   mailbox daily cap not reached,
                   ≥ N minutes since previous send from the same mailbox (jitter 2–9 min)
    lead.scheduled_at = slot (store in UTC)
```

- **Weekends differ by country** (e.g. Friday–Saturday in Saudi Arabia; Saturday–Sunday in the UAE and in Lebanon). Keep a per-country calendar and a holiday API (Nager.Date, Calendarific).
- **Throttle:** a few dozen sends per mailbox per day with random gaps looks human; ramp new mailboxes slowly (warm-up).
- **Learn:** after ~500 sends per segment, compare reply rate by hour bucket and shift windows (multi-armed bandit or simple A/B).

### 10d. Tools
- Built-in send-time windows: Instantly, Smartlead, lemlist, Saleshandy, Apollo sequences, Reply.io.
- DIY: a job queue (BullMQ, Celery, Cloud Tasks), cron (GitHub Actions, Cloudflare Cron Triggers), n8n schedule nodes, or an agent's scheduled tasks.

---

## Step 11 — Sending infrastructure and deliverability

### 11a. Email: what not to use

Transactional and marketing ESPs (e.g. **Postmark, SendGrid, Mailgun, Brevo, Mailjet, MailerSend, Maileroo**) forbid cold/unsolicited email or scraped lists in their acceptable-use policies and suspend accounts that do it. Don't send cold outreach through them.

### 11b. Email: what to use

| Layer | Recommendation | Tools |
|---|---|---|
| Domain | A **secondary domain** close to your brand (e.g. `get-youragency.com`), never your main domain | Any registrar |
| Mailboxes | Real mailboxes on Google Workspace or Microsoft 365 (several per domain) | Google Workspace, Microsoft 365, Zoho Mail |
| Authentication | SPF, DKIM, DMARC (start `p=none`, then tighten), custom tracking domain | DNS provider, MXToolbox, dmarcian, EasyDMARC |
| Warm-up | 2–4 weeks before volume | Instantly warm-up, lemwarm, Mailreach, Warmbox |
| Sequencer | Rotates mailboxes, schedules, stops on reply, handles unsubscribes | Instantly, Smartlead, lemlist, Saleshandy, Woodpecker, Reply.io, Apollo, Mailshake |
| Gmail-native (small volume) | Mail merge from your own Gmail/Workspace | GMass, YAMM (Yet Another Mail Merge), Gmail API |
| Monitoring | Spam rate, domain reputation | Google Postmaster Tools, Microsoft SNDS, GlockApps |

**Hard limits and rules to respect** ⚠️
- Google Workspace accounts can send up to **2,000 messages/day** (1,500 via mail merge; 500 on trial accounts). Consumer Gmail accounts have much lower limits. Staying far below these is safer.
- Gmail's sender guidelines: keep user-reported **spam rate below 0.1% and never reach 0.3%**; marketing mail needs **one-click unsubscribe** and opt-outs honoured within 48 hours; senders of roughly **5,000+ messages/day to Gmail** are "bulk senders" and must also publish **DMARC**.
- **Sending cold email from a personal Gmail address** risks the account; use the secondary-domain setup above.

### 11c. WhatsApp

- The **WhatsApp Business Platform** (Cloud API) requires that you **obtain opt-in before messaging people**. Since November 2024 the opt-in can be general (not WhatsApp-specific), but it must exist. Sending without opt-in can get the number blocked or the account suspended.
- Business-initiated messages outside the 24-hour customer-service window must use **approved templates**, charged **per delivered message** (per-message pricing since 1 July 2025; service-message charges from 1 October 2026) ⚠️.
- **Unofficial automation** of the WhatsApp app (browser-automation libraries) breaches WhatsApp's terms and gets numbers banned. Don't use it for outreach.

**Compliant ways to use WhatsApp in this pipeline**
1. Put a **"Chat on WhatsApp"** button (wa.me link) in the email and the demo. When *they* message first, you may reply freely within the service window.
2. After a sales call where they agree, record the opt-in and then use templates.
3. Salespeople message manually only after consent.

| Need | Tools (official BSPs / platforms) |
|---|---|
| WhatsApp API access | Meta Cloud API directly, Twilio, 360dialog, Infobip, Gupshup, MessageBird/Bird, Vonage, Sinch |
| Team inbox + CRM | WATI, respond.io, Interakt, SleekFlow, Trengo, Supersei |

### 11d. Phone and SMS

- **Calls by salespeople** are often the best first touch for small businesses with only a phone number. Use a dialer with call notes: Aircall, JustCall, Allo, CloudTalk, Kixie.
- SMS marketing has its own consent rules per country ⚠️; use it only where consent exists.

---

## Step 12 — Tracking engagement and hot-lead alerts

| Event | How | Tools |
|---|---|---|
| Email open | Pixel (unreliable: Apple Mail privacy pre-loads images) | Sequencer built-in |
| Link click | Redirect via a custom tracking domain | Sequencer, Dub, Short.io, Bitly |
| **Demo visit** (most reliable signal) | Unique token in the demo URL → analytics event with `lead_id` | Plausible, Umami, PostHog, Cloudflare Web Analytics, Vercel Analytics, GA4 |
| Time on demo / sections viewed | Scroll-depth and click events | PostHog, Microsoft Clarity, Hotjar |
| Reply | Sequencer stops the sequence on reply; classify intent with an LLM | Instantly/Smartlead inboxes, Gmail API + LLM |
| WhatsApp click | wa.me link wrapped in a tracking redirect | Dub, Short.io |

**Hot-lead rule (example):** demo opened ≥ 2 times **or** > 60 s on page **or** clicked "order/booking" → set `stage = engaged`, notify the assigned salesperson (Slack, Teams, WhatsApp to your own team, email, CRM task) with lead card + demo link + suggested opener.

---

## Step 13 — Sales hand-off and follow-up cadence

### 13a. Cadence (example, adjust per market)

| Day | Action | Owner |
|---|---|---|
| 0 | Email with demo link (scheduled slot) | Automation |
| 0–1 | If demo opened → call within 1–4 business hours | Sales |
| 2 | Follow-up email: one new detail (e.g. "added your Arabic menu") | Automation |
| 3 | Call if not reached | Sales |
| 5 | Follow-up: social proof (similar business, results) | Automation |
| 7 | Final: "preview expires on {{date}}; reply to keep it" | Automation |
| 8+ | Stop. Recycle to a quarterly nurture only if no opt-out | — |

Stop every sequence immediately on reply, unsubscribe, bounce or "not interested".

### 13b. Sales kit (generate per lead)
- One-page **call brief**: business facts, observed gaps, demo link, suggested package and price range, likely objections.
- **Objection handlers**: "We have Facebook", "Too expensive", "We already have someone", "Send me details".
- **Booking link** for a 15-minute walkthrough: Calendly, Cal.com, Google Calendar appointment schedules, Zoho Bookings.
- **Close**: proposal + e-signature + payment link (DocuSeal, Documenso, DocuSign, PandaDoc; Stripe, Paddle, PayPal, or local gateways).

### 13c. CRM

| Scale | Tools |
|---|---|
| Starting | Google Sheets / Airtable / Notion with status columns and views per salesperson |
| Small team | HubSpot (free tier), Zoho Bigin, Pipedrive, Folk, Attio, Close |
| WhatsApp-heavy markets | respond.io, WATI, Supersei, Kommo |

---

## Step 14 — Orchestration and automation

### 14a. Orchestrator options

| Option | Strengths | Watch-outs |
|---|---|---|
| **n8n** (self-hosted or cloud) | Visual workflows, code nodes, cron, huge connector set, self-host to keep costs near zero | Needs a server for self-hosting |
| **Make** | Visual, strong data mapping | Operation-based pricing |
| **Zapier** | Easiest, most connectors | Expensive at volume |
| **Pipedream / Activepieces / Windmill** | Code-first with triggers | — |
| **Plain code + scheduler** | Python/Node scripts + GitHub Actions / Cloud Run Jobs / Cloudflare Workers cron | Most control; you own retries and logging |
| **AI agent with tools** (e.g. Claude with connectors/MCP servers and scheduled tasks) | Can research, write, build and adapt; good for the human-approval steps | Needs explicit approval gates for spending and sending |
| **Durable workflows** | Temporal, Inngest, Trigger.dev for long multi-day sequences | Engineering effort |

### 14b. Suggested job layout

```
job_discover      (weekly)      → raw/leads_*.json
job_clean_enrich  (after discover) → leads table (status: qualified)
job_score         (after enrich) → tier A/B/C
job_build_demos   (daily, batch of N tier-A) → demo_url, demo_expires_at
job_design_msgs   (after build)  → message variants (status: ready_for_review)
[HUMAN GATE]      approve sample + batch
job_schedule      (after approval) → scheduled_at per lead
job_send          (every 5 min)  → sends due items, respects caps & suppression
job_track         (webhooks)     → engagement events, hot-lead alerts
job_followups     (hourly)       → next steps per cadence
job_expire_demos  (hourly)       → expire/takedown, reactivation on request
job_report        (daily)        → KPI digest to the team
```

### 14c. Reliability rules
- Every job is **idempotent** (check status before acting; store external IDs).
- **Retries with backoff** for API errors; **circuit breaker** when credits run out or spam rate rises.
- **Audit log** of every send: who, when, which template, which consent basis.
- Secrets in a vault/env vars, never in prompts or sheets.

---

## 15. Compliance, platform terms and ethics gate

Run this checklist **before every batch**. If any item fails, do not send.

### 15a. Law (examples; get local legal advice) ⚠️

| Jurisdiction | Key points for B2B cold outreach |
|---|---|
| **Lebanon** — Law No. 81/2018 (Electronic Transactions and Personal Data) | Unsolicited marketing e-mails to an identifiable person need that person's consent (with limited exceptions); people can object to processing for marketing |
| **EU/EEA** — GDPR + ePrivacy national laws | B2B outreach may rely on legitimate interest in some countries; others require consent; always offer opt-out and honour data-subject rights |
| **UK** — UK GDPR + PECR | Corporate subscribers: opt-out model; sole traders/partnerships treated like individuals |
| **USA** — CAN-SPAM | Opt-out model; truthful headers/subject, physical address, working unsubscribe honoured within 10 business days |
| **UAE / Saudi Arabia / other GCC** | Data-protection laws (e.g. UAE PDPL, KSA PDPL) and telecom regulator rules on marketing messages; check per country |

### 15b. Platform terms ⚠️

| Platform | Constraint that matters here |
|---|---|
| Google Maps Platform | Place IDs may be cached; most other Maps content has caching limits (e.g. coordinates 30 days) and attribution rules. Scraping Google Maps outside the APIs conflicts with Google's terms |
| Meta (Facebook, Instagram, WhatsApp) | No automated scraping; WhatsApp business messaging requires prior opt-in; no unofficial WhatsApp automation |
| Delivery apps / marketplaces | Usually forbid scraping menus/prices |
| Email service providers | Transactional/marketing ESPs forbid cold email (Section 11a) |
| Vercel | Hobby (free) plan is non-commercial only |

### 15c. Ethics and brand safety
- Demo pages are clearly labelled **concepts by your agency**, `noindex`, on your own domain, and never pretend to be the business's official site.
- Don't use the business's trademarks in ads or domains.
- Take a demo down within 24 hours of a request; delete their data on request.
- Never fabricate reviews, prices, awards or testimonials.
- One message per business per campaign; respect "no".

### 15d. Pre-send checklist (machine-checkable)
- [ ] Lead not in suppression list (unsubscribed, bounced, complained, do-not-contact, existing customer)
- [ ] Email verified (or channel = call)
- [ ] Consent basis recorded for the lead's jurisdiction and channel
- [ ] Message includes sender identity, physical address, opt-out
- [ ] One-click unsubscribe header present (email)
- [ ] Demo labelled as concept, `noindex`, expiry shown
- [ ] Mailbox daily cap and spam-rate guard OK
- [ ] Human approved this template and this batch

---

## 16. KPIs, testing and iteration

| Funnel stage | KPI | Healthy direction |
|---|---|---|
| Discovery | Cost per qualified lead | ↓ |
| Enrichment | % leads with a verified channel | ↑ |
| Demo | Cost and minutes per demo | ↓ |
| Delivery | Bounce rate, spam-complaint rate | < 2% bounces; spam < 0.1% |
| Engagement | Demo-visit rate (visits ÷ delivered) | ↑ — the north-star metric |
| Conversation | Reply rate, positive-reply rate | ↑ |
| Sales | Meetings booked, close rate, time to close | ↑ / ↓ |
| Revenue | First-sale value, 90-day expansion revenue per client | ↑ (measures "more than one sale") |

**Experiments to run:** subject line A/B; demo screenshot vs no screenshot; expiry 3 vs 7 vs 14 days; send window by category; Tier A full demo vs Tier B template demo conversion; language variants.

---

## 17. Quick-pick stacks by budget

| Budget | Discovery | Enrichment | Demo | Hosting | Sending | Orchestration | CRM |
|---|---|---|---|---|---|---|---|
| **~$0 (pilot, ≤100 leads)** | Official Places API within free monthly usage, or OSM | Website crawl for emails + free verifier credits | Static SSG templates or WordPress Playground blueprints | Cloudflare Pages (one project, folder per lead) | Your Google Workspace mailbox via GMass/YAMM, small batches | Python scripts + GitHub Actions cron, or an AI agent with approval gates | Google Sheets |
| **Low (hundreds/month)** | Managed maps-data provider | Email finder + verifier | WP master templates → static export; InstaWP for hot leads | Cloudflare Pages + Workers for expiry | Secondary domain, 3–5 warmed mailboxes, Instantly/Smartlead/lemlist | n8n self-hosted | HubSpot free / Bigin |
| **Scale (thousands/month)** | Provider + official APIs | Waterfall enrichment (Clay or similar) | Headless WP or SSG pipeline with CI | Cloudflare Workers for Platforms / own VPS / Vercel Pro | Multiple domains, inbox rotation, deliverability monitoring | Temporal/Inngest + n8n | Pipedrive / HubSpot paid / respond.io for WhatsApp |

---

## Appendix A — Prompt templates for each step

**A1. Category validation (Step 2)**
```
You are classifying a business into exactly one of these tabs: {{tab_list}}.
Google categories (ordered, first = primary): {{categories}}.
Rules: use the first category that clearly matches a tab; "hospital" anywhere → Hospitals;
"dental" → Dentists; generic categories ("Store", "Market") → return "UNSURE".
Return JSON: {"tab": "<tab or UNSURE or NONE>", "reason": "<short>"}.
Do not use outside knowledge about the business.
```

**A2. Product extraction (Step 5)**
```
Extract the business's own products or services from the page content below.
Return JSON matching this schema: {{schema}}.
Only include items that appear on the page. Never invent prices; use null.
Include the source URL for every item.
PAGE URL: {{url}}
PAGE CONTENT: {{markdown}}
```

**A3. Demo copy (Step 6)**
```
Write website copy for a concept site for {{name}}, a {{category}} in {{town}}.
Facts you may use (and nothing else): {{lead_record_json}}.
Sections: hero (≤12 words), about (≤60 words, no invented history), {{category_sections}}.
Language(s): {{languages}}. Tone: warm, local, professional.
Do not claim awards, years in business, certifications or prices not in the facts.
```

**A4. Outreach email (Step 9)**
```
Write a short cold email (≤120 words) from {{sender}} at {{agency}} to {{name}}.
Personalisation facts: {{observation}}, {{one_product}}, rating {{rating}} ({{reviews}} reviews).
Goal: get them to open {{demo_url}} (live until {{expiry}}).
Must include: sender identity, physical address {{address}}, opt-out line.
No hype words, no false urgency, no attachments. Return subject, preheader, body (plain + simple HTML).
```

**A5. Reply classification (Step 12)**
```
Classify this reply: INTERESTED | QUESTION | NOT_NOW | NOT_INTERESTED | UNSUBSCRIBE | WRONG_PERSON | AUTO_REPLY.
Return JSON {"label": "...", "summary": "<1 sentence>", "suggested_next_step": "..."}.
REPLY: {{text}}
```

**A6. Sales call brief (Step 13)**
```
Create a one-page call brief for a salesperson about {{name}}.
Include: who they are (facts only), observed gaps, what the demo shows, recommended package
from {{packages}}, 3 likely objections with one-line answers, and a 2-sentence opener.
Facts: {{lead_record_json}}. Engagement: {{events}}.
```

---

## Appendix B — Code and config snippets

**B1. Phone validation and formatting (Python)**
```python
import phonenumbers
def format_phone(raw, default_region):
    try:
        n = phonenumbers.parse(raw, default_region)
    except phonenumbers.NumberParseException:
        return None
    if not phonenumbers.is_valid_number(n):
        return None
    n.extension = None  # some sources store a second number as an "extension"
    return phonenumbers.format_number(n, phonenumbers.PhoneNumberFormat.INTERNATIONAL)
```

**B2. Website vs social split (Python)**
```python
from urllib.parse import urlparse
SOCIAL = ("facebook.com", "fb.com", "fb.me", "instagram.com", "instagr.am")
def split_web(url):
    if not url: return ("No", "")
    host = (urlparse(url if "//" in url else "https://" + url).hostname or "").lower()
    if any(host == h or host.endswith("." + h) for h in SOCIAL):
        return ("No", url)          # social page is not a website
    return (url, "")
```

**B3. Nearest-area assignment (Python)**
```python
import math
def haversine(a, b):
    (lat1, lon1), (lat2, lon2) = a, b
    p1, p2 = math.radians(lat1), math.radians(lat2)
    dp, dl = p2 - p1, math.radians(lon2 - lon1)
    h = math.sin(dp/2)**2 + math.cos(p1)*math.cos(p2)*math.sin(dl/2)**2
    return 2 * 6371.0088 * math.asin(math.sqrt(h))
def assign_area(lat, lng, areas):  # areas: [(label, lat, lng, radius_km)]
    hits = [(haversine((lat, lng), (a[1], a[2])), a[0]) for a in areas
            if haversine((lat, lng), (a[1], a[2])) <= a[3]]
    return min(hits)[1] if hits else None
```

**B4. WordPress Playground blueprint per lead (JSON)**
```json
{
  "$schema": "https://playground.wordpress.net/blueprint-schema.json",
  "landingPage": "/",
  "preferredVersions": {"php": "latest", "wp": "latest"},
  "siteOptions": {"blogname": "{{business_name}} — concept by {{agency}}"},
  "steps": [
    {"step": "installTheme", "themeData": {"resource": "url", "url": "https://demos.example.com/themes/{{category}}.zip"}},
    {"step": "importWxr", "file": {"resource": "url", "url": "https://demos.example.com/content/{{lead_slug}}.xml"}},
    {"step": "setSiteOptions", "options": {"blog_public": 0}}
  ]
}
```
Share as `https://playground.wordpress.net/?blueprint-url=https://demos.example.com/bp/{{lead_slug}}.json`, or self-host Playground for reliability. Check the current Blueprint step names in the Playground docs ⚠️.

**B5. Demo expiry at the edge (Cloudflare Worker sketch, JavaScript)**
```js
export default {
  async fetch(req, env) {
    const url = new URL(req.url);
    const slug = url.pathname.split("/")[2];            // /d/<slug>/...
    const meta = await env.DEMOS.get(slug, "json");      // KV: {expires_at, lead_id}
    if (!meta) return new Response("Not found", {status: 404});
    if (Date.now() > Date.parse(meta.expires_at)) {
      return env.ASSETS.fetch(new Request(new URL("/expired.html", url), req));
    }
    // log a view for hot-lead scoring
    await env.VIEWS.put(`${slug}:${Date.now()}`, "1", {expirationTtl: 60 * 60 * 24 * 90});
    return env.ASSETS.fetch(req);
  }
};
```

**B6. Email authentication DNS (examples — replace values)**
```
@        TXT  "v=spf1 include:_spf.google.com ~all"
google._domainkey TXT "v=DKIM1; k=rsa; p=<from your mail provider>"
_dmarc   TXT  "v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com; fo=1"
```

**B7. One-click unsubscribe headers (email)**
```
List-Unsubscribe: <https://yourdomain.com/u/{{token}}>, <mailto:unsub@yourdomain.com?subject={{token}}>
List-Unsubscribe-Post: List-Unsubscribe=One-Click
```

---

## Appendix C — Reference links

Check these before implementation; terms and limits change.

- Vercel fair use guidelines (Hobby = non-commercial): https://vercel.com/docs/limits/fair-use-guidelines
- Vercel Hobby plan: https://vercel.com/docs/plans/hobby
- Headless WordPress with Next.js on Vercel: https://vercel.com/kb/guide/wordpress-with-vercel
- WordPress templates on Vercel (incl. ServerlessWP): https://vercel.com/templates/wordpress
- WordPress Playground — using Blueprints: https://developer.wordpress.org/playground/blueprints/using-blueprints/
- WordPress Playground — quick start for developers: https://developer.wordpress.org/playground/developers/build-an-app/
- InstaWP free tier: https://instawp.com/free-tier/
- InstaWP demo expiry via templates: https://docs.instawp.com/en/article/how-to-set-expiry-time-for-demo-sites-using-instawp-templates-1rtgpfw
- Cloudflare Pages limits: https://developers.cloudflare.com/pages/platform/limits/
- Cloudflare Pages Functions pricing (static requests free): https://developers.cloudflare.com/pages/functions/pricing/
- Gmail email sender guidelines FAQ: https://support.google.com/mail/answer/14229414
- Gmail sending limits in Google Workspace: https://support.google.com/a/answer/166852
- WhatsApp Business Platform pricing: https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing
- WhatsApp opt-in requirements: https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in
- Google Maps Platform March 2025 pricing changes: https://developers.google.com/maps/billing-and-pricing/march-2025
- Google Maps Platform service-specific terms (caching): https://cloud.google.com/maps-platform/terms/maps-service-terms
- Lebanon data protection overview (DLA Piper): https://www.dlapiperdataprotection.com/?c=LB&t=law
- Belkins best-time-to-send study (2026): https://belkins.io/blog/best-time-to-send-email
- lemlist best day/time to send: https://lemlist.com/blog/best-day-to-send-emails
