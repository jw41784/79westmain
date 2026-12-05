# 79th on Main - Digital Guest Guidebook

## Project Overview
A digital guidebook and marketing site for "79th on Main," a luxury barn retreat at
**79 West Main Street, Trumansburg, NY 14886**, in the Finger Lakes region of New York
(lat 42.5437827, lon -76.6688425). The site is a small set of static, hand-written
HTML pages: a marketing landing page, an in-stay guest guidebook, a regional area
guide, and a standalone booking page. It is QR-code driven — guests scan codes placed
around the property to deep-link into guidebook sections.

> **Location note:** the property is in Trumansburg, NY. The owners (Jason & Kristen)
> are originally from State College, PA — keep that distinction; the property's address,
> geo coordinates, and Google Business data must stay NY, not PA.

## Development Status
**Live in production.** The original "coming soon" / barn-raising animation page has
been replaced by the full multi-page site below.

## Pages
- **index.html** — Marketing landing page (brand hero, copy, links into the guides).
- **house-guide.html** — Core in-stay guest guidebook: WiFi, door lock (Schlage Encode),
  arrival/parking/drive times, TV / Apple TV, appliances, climate (mini-splits for
  heating + cooling, radiators + hallway Google Nest thermostat for main heat), emergency contacts, check-out.
  Includes host bio. This page is the source of truth for house facts; keep
  airbnb-listing-copy.md in step with it.
- **regional-guide.html** — Finger Lakes area guide: wine trails, breweries, farmers
  markets, dining (village + Ithaca), waterfalls, Watkins Glen and Ithaca attractions.
  Largest page.
- **book.html** — Standalone booking page, SEO-tuned for Google Business (LodgingBusiness
  structured data). Intentionally isolated — no links to the guidebook pages.
- **google-banner.html** — Utility page that generates a Google Maps banner image
  (noindex; blocked in robots.txt).
- **qr-cards.html / qr-cards.pdf** — Printable 4×4″ laminated QR cards placed around the
  barn (Nest, mini-splits, TV, coffee, kitchen, fire pit, grill, front door, check-out, help,
  WiFi join, welcome, explore). QR codes are baked-in SVG linking to `house-guide#<id>`
  anchors — keep those ids (`nest`, `mini-splits`, `tv`, `coffee`, `appliances`, `fire-pit`,
  `grill`, `door-lock`, `welcome`, `checkout`, `help`) stable or the printed cards break.
  Card text is condensed from house-guide.html; when a house fact changes, update the
  card and re-export the PDF. Not deployed (.assetsignore).
- **404.html** — Branded not-found page, served by Cloudflare via
  `not_found_handling = "404-page"` in wrangler.toml (catches mistyped QR URLs).

Cross-linking: index ↔ house-guide ↔ regional-guide. book.html stands alone by design.

**Indexing policy:** index, book, and regional-guide are indexed and in the sitemap.
house-guide carries `noindex, follow` and is *not* in the sitemap — it contains the
guest WiFi password and lock instructions, and guests reach it by QR code or the Airbnb
link, not search. Do not add a robots.txt Disallow for it (that would hide the noindex
tag from crawlers).

## Key Features
- **Typography**: Custom Charlton font (served as WOFF2, `font-display: swap`) with wide
  letter spacing (0.405em).
- **Brand Colors**: Sage green (#9BAE9B), warm taupe (#7C766C), cream beige (#D8C9B4),
  rust brown (#8E4B35). For *text on cream*, use the darker accessible variants:
  deep sage #526452 and deep taupe #666055 (the originals fail WCAG contrast as text).
- **SEO**: Per-page meta description, Open Graph tags (og-image.jpg), canonical URLs,
  robots.txt + sitemap.xml; book.html carries schema.org LodgingBusiness data for
  Google Business.
- **Offline / PWA**: sw.js caches both guides (network-first for pages) so the guidebook
  works on spotty rural cell coverage; manifest.webmanifest makes it installable.
  **Cache discipline:** assets (images/fonts) are cache-first under stable filenames —
  when replacing any deployed image or font, bump the `CACHE` version in sw.js or
  returning visitors will keep the old file. HTML is network-first, so text edits
  need no bump.
- **Guest conveniences**: inline WiFi QR code + copy-password button (house-guide),
  Google Maps links on every place entry (regional-guide), sms:/tel: host links,
  nearest hospital + poison control in the emergency box, print stylesheet on the
  house guide.
- **Accessibility**: landmark elements (header/nav/main/footer), skip links on the
  guides, and `prefers-reduced-motion` rules on every page (the landing page has
  infinite decorative animations that must stop for motion-sensitive users).
- **Auto-deploy**: GitHub push → Cloudflare Workers. `.assetsignore` keeps *.md, *.toml,
  and source assets (Charlton.otf, BARN transparent.png) off the public site; `_headers`
  sets long-lived cache for images/fonts plus baseline security headers
  (nosniff, frame-options, referrer-policy, permissions-policy). No CSP — pages rely
  on inline styles/scripts.
- **Content freshness**: the regional guide names real businesses. Verify before
  recommending — Hazelnut Kitchen (Trumansburg) closed Oct 2025 and Lucky Hare's
  Ithaca taproom closed in 2023; both were removed in Sept 2026.

## Tech Stack
- **Frontend**: Vanilla HTML/CSS, no build step, no framework.
- **Fonts**: Charlton (custom OTF), Raleway, Libre Baskerville (Google Fonts).
- **Deployment**: Cloudflare Workers (static assets, see wrangler.toml).
- **Repository**: https://github.com/jw41784/79westmain
- **Production URL**: https://79westmain.com  (Workers dev URL: https://79westmain.jw41784.workers.dev/)

## File Structure
```
├── index.html              # Marketing landing page
├── house-guide.html        # In-stay guest guidebook (WiFi QR, print styles)
├── regional-guide.html     # Finger Lakes regional guide (maps links)
├── book.html               # Standalone booking / SEO page
├── google-banner.html      # Google Maps banner image generator
├── 404.html                # Branded not-found page (Cloudflare 404-page handling)
├── qr-cards.html / .pdf    # Printable QR cards for around the barn (not deployed)
├── sw.js                   # Service worker (offline caching of the guides)
├── manifest.webmanifest    # PWA manifest (installable guest guide)
├── robots.txt / sitemap.xml# Crawl directives + canonical URL list
├── _headers                # Cloudflare cache-control rules for static assets
├── .assetsignore           # Files excluded from the public deploy
├── wrangler.toml           # Cloudflare Workers config
├── Charlton.woff2          # Custom display font (deployed)
├── Charlton.otf            # Font source (not deployed)
├── favicon.svg             # Brand mark
├── barn-logo.webp          # Optimized barn logo (deployed)
├── BARN transparent.png    # Barn logo source (not deployed)
├── apple-touch-icon.png    # iOS home-screen icon (also icon-512.png for PWA)
├── main house.jpg          # Hero photo (optimized)
├── og-image.jpg            # 1.91:1 social/OG crop of the hero photo
├── plan.md                 # Original project plan (historical)
├── guidebook.md            # Guidebook content draft
├── airbnb-listing-copy.md  # Listing copy
└── CLAUDE.md               # This development guide
```

## Development Commands
No build process — static HTML. Edit a page and push; Cloudflare Workers deploys.

## Git Workflow
All changes should be automatically committed and pushed to git after completion unless
explicitly told not to.

## Brand Voice
**Tone**: Warm, romantic, and aspirational—but never pretentious. Speaks directly to the
guest's desire for escape.

**Current Copy**: "Wake up to the sound of birdsong and the scent of fresh coffee drifting
through the kitchen. Trade your to-do list for a front porch rocking chair and a good book.
The perfect blend of barn charm and boutique hotel comfort."
