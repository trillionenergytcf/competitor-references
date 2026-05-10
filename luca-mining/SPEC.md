# Luca Mining Landing Page — LeadPages Handoff Spec

**Source URL:** https://invest.profitandsense.com/luca-mining/
**Captured:** 2026-05-10
**Publisher:** Profit and Sense (a Market One Media Group property)
**Page format:** Sponsored research / lead-gen landing page
**Page title:** Luca Mining | Canadian Based Commercial Production in Mexico
**OG image:** https://invest.profitandsense.com/luca-mining/wp-content/uploads/sites/5/2025/07/Luca-Employees-in-Mine.webp

---

## 1. Brand palette (computed from live page)

| Role | Hex | RGB | Usage |
|---|---|---|---|
| Primary teal (brand) | `#3BA29C` | rgb(59, 162, 156) | H4 headers, accent buttons, primary brand mark |
| Light teal | `#70BDB9` | rgb(112, 189, 185) | Subhead text, hover states |
| Olive / khaki gold | `#C0B661` | rgb(192, 182, 97) | H2 headlines, card border accents |
| Bright yellow | `#FFEE02` | rgb(255, 238, 2) | Primary CTA fill |
| Yellow hover | `#FFEE37` | rgb(255, 238, 55) | CTA hover state |
| Dusty rose | `#7B6469` | rgb(123, 100, 105) | Secondary backgrounds (some cards) |
| Dark navy | `#1C2B38` | rgb(28, 43, 56) | H3 body headers, dark sections, footer |
| Body navy | `#1C2B39` | rgb(28, 43, 57) | Default body text color |
| Body text grey | `#333333` | rgb(51, 51, 51) | Secondary text, table borders |
| Cream / off-white | `#F1F5EB` | rgb(241, 245, 235) | Inverse text on dark sections |
| Page background | `#FFFFFF` | white | Page base |

**LeadPages mapping:** set Primary = `#3BA29C` (teal), Secondary = `#C0B661` (olive headline), CTA = `#FFEE02` with text in `#1C2B38`. Backgrounds alternate white / dark navy `#1C2B38`.

## 2. Typography (computed)

| Element | Font family | Size | Weight | Line height | Letter spacing | Transform | Color |
|---|---|---|---|---|---|---|---|
| H1 (hero) | Oswald, sans-serif | 78px | 600 | 85.8px | 3px | UPPERCASE | `#FFFFFF` |
| H2 (section headlines) | Oswald, sans-serif | 56px | 600 | 67.2px | 1px | UPPERCASE | `#C0B661` (olive) |
| H3 (subhead) | Manrope, sans-serif | 20px | 700 | 20px | normal | normal | `#1C2B38` |
| H4 (eyebrow / stat label) | Oswald, sans-serif | 32px | 600 | 41.6px | normal | UPPERCASE | `#3BA29C` (teal) |
| Body | Manrope, sans-serif | 15px | 400 | ~1.6 | normal | normal | `#1C2B39` |

**LeadPages mapping:** import Oswald (display headings) and Manrope (body) from Google Fonts. Set H1/H2 to UPPERCASE with positive letter spacing. Body always Manrope.

## 3. Page IA (section-by-section, in document order)

### Section 1 — Sticky top bar / logo
- Logo: Luca Mining wordmark (Pantone CMYK), `110×42px`
  Asset: `wp-content/uploads/sites/5/2025/06/LUCA_Logo_PantoneCMYK.png`
- No nav links visible — logo only on this style of page

### Section 2 — Full-bleed hero
- Background: large drone/site photo, dark gradient overlay
- H1 (Oswald 78px white uppercase, 3px tracking): `MEXICO'S POLYMETALLIC POWERHOUSE`
- Subtitle (script/serif accent or Manrope italic, lighter): `Gold, Silver, Copper, Zinc, and Lead in Two Mines with One Vision`
- Single CTA (yellow `#FFEE02`, dark text): `Download Research Report` → anchor `#maincta`

### Section 3 — Three-stat value-prop block (white background)
Three cards side by side, each with: image (square photo, ~360×360), big number eyebrow (Oswald), unit caption, single sentence.

| # | Image | Big number | Unit | Caption |
|---|---|---|---|---|
| 1 | Value-Prop-1.webp | `100,000` | Ounces / Annually | 80,000–100,000 gold-equivalent ounces forecasted for 2025 |
| 2 | Luca-Employees-in-Mine.webp | `$500M+` | Capital | $500M+ invested in infrastructure, reducing capital risk |
| 3 | Value-Prop-3.webp | `2026` | Mid of Year | Debt-free by mid-2026, enhancing financial stability |

CTA at bottom of block: `Download Research Report` → `#maincta`

### Section 4 — Lead form (anchor target: `#maincta`)
H2 eyebrow: `INVEST IN LUCA`
H1 of form section: `Download Research Report`

Side image: `3-guys-1-luca.webp` (~427×603, executives photo)

**Form spec:**
- Form ID: `sib_signup_form_2` (Sendinblue / Brevo backend on the live page; LeadPages will use its own backend)
- Action: posts to same page URL on live, capture handled by Brevo
- Fields:
  - `FirstName` — text, placeholder `Full Name*`, required
  - `email` — email, placeholder `Email Address*`, required
  - `terms` — checkbox, required (privacy + marketing consent)
- Submit button: `Download Research Report Now` (yellow `#FFEE02`, dark text)
- Consent text below form:
  > By completing this form, I acknowledge that I have read and agree to the Privacy Policy.
  >
  > I consent to receive marketing and informational emails from Luca Mining Corp. Ltd and from Market One Media Group, Inc.

### Section 5 — THE COMPANY
- H4 eyebrow (teal): `THE COMPANY`
- H2 (olive uppercase): `MINING SUCCESS, DELIVERING VALUE`
- H3 subhead: `Diversified Polymetallic Production`
- Body paragraph:
  > Luca Mining (TSX.V: LUCA) is a publicly-traded, cash-generating, growth-focused Canadian mining company operating two high-potential fully operational polymetallic mines in Mexico: Campo Morado in Guerrero and Tahuehueto in Durango. Our diversified production includes gold, silver, copper, zinc, and lead, offering investors exposure to both precious and base metals.
- H3 sub-sub: `A Strong Foundation`
- Three small badges/icons in a row:
  - `Publicly Traded`
  - `Cash Generating`
  - `Growth Focused`
- Section accent image: `Drone-footage-industy.webp` (~576×470)
- CTA at bottom: `Download Research Report`

### Section 6 — REASONS TO INVEST
- H4 eyebrow (teal): `REASONS TO INVEST`
- H2 (olive): `WHY INVEST IN LUCA MINING?`
- 6 reason cards, each with a small ~105×100 icon and a sentence. Cards use olive `#C0B661` border accents.

| Reason | Icon asset | Body |
|---|---|---|
| Strong Production Growth | `2025/06/16.png` | Luca expects 38% revenue growth and 152% EBITDA increase over the next two years. |
| Diversified Metals Portfolio | `2025/06/17.png` | Luca offers investors exposure to both the defensive gold and silver market and the cyclical copper and zinc market. |
| De-risked Operations | `2025/06/31.png` | Luca's infrastructure is fully built and mines are operational with expansion potential. |
| Exploration Upside | `2025/06/20.png` | Luca's resources are underexplored with near-term expansion opportunities. |
| Financial Strength | `2025/06/33.png` | (full body text in indexed source — pull from source if needed) |
| (sixth reason) | `2025/06/32.png` | (full body text in indexed source — pull from source if needed) |

### Section 7 — Two High-Value Assets Driving Growth (split layout)
- H2 (olive): `TWO HIGH-VALUE ASSETS DRIVING GROWTH`
- Two columns side-by-side, each with a Mexico locator map, headline, and stat block.

**Campo Morado (left)**
- Map asset: `campo-map-1024x721-1_result.webp` (~400×282 displayed)
- H4: `CAMPO MORADO`
- H5: `A Cash Flowing Polymetallic Mine`
- Stats: `2,400 tpd`
- Body:
  > This property spanning an impressive 121 square kilometres, is home to Luca's underground operation located in the state of Guerrero, Mexico. This fully operating asset is capable of processing 2,400 tpd, bringing a consistent cash flow to the Company and providing exposure to the precious and base metal markets by producing zinc, copper, lead, silver, and gold. With optimization as one of Luca's key goals, investors can expect to see a focus on metallurgical improvements to increase metal recoveries.

**Tahuehueto (right)**
- Map asset: `tahuehueto-map-1024x721-1_result.webp`
- H4: `TAHUEHUETO`
- H5: `The Next Big Gold Mine in Mexico`
- Stats: `1,000 tpd` and `~40,000 oz AuEq`
- Body:
  > This property spans 75 square kilometres in a prolific mineral belt located in Durango, Mexico. As production nears full scale at 1,000 tpd, annual output is expected to be approximately 40,000 oz AuEq. With at least 12 mineralized zones hosted within a structurally controlled epithermal system, Tahuehueto holds potential for a district-scale discovery.
- Section accent image: `Orange-mountain-drone-footage.webp` (~504×700)
- CTA: `Download Research Report`

### Section 8 — Global Demand for Our Metals
- H2: `GLOBAL DEMAND FOR OUR METALS`
- Three commodity cards (icons + copy):

| Metal block | Body |
|---|---|
| `GOLD & SILVER` | (pull body from indexed source if needed) |
| `ZINC & LEAD` | Zinc and lead continue to be vital for construction, battery production, and renewable energy storage, ensuring their long-term relevance in a rapidly evolving market. |
| `COPPER` | Copper is essential for electrification, EV expansion, and infrastructure growth, with prices expected to surpass $12,000 per tonne by the end of the decade. |

### Section 9 — Leadership: A Proven Team Driving Success
- H4 eyebrow: `THE TEAM`
- H2: `LEADERSHIP: A PROVEN TEAM DRIVING SUCCESS`
- H3: `Management Team`

**Management headshots + bios** (each card: round headshot ~78×78 small + larger photo, name, title, bio paragraph):

| Person | Role | Headshot |
|---|---|---|
| Dan Barnholden | Chief Executive Officer | `Dan-Barnholden.png` |
| Lisa Dea, CPA, CA | Chief Financial Officer | `Lisa-Dea.png` |
| Ramon Mendoza Reyes | (Senior role — pull title from source) | (asset) |
| Ramon Perez | (Senior role) | (asset) |

**Board / Director cards** (smaller circle headshots):

| Person | Role | Headshot |
|---|---|---|
| Sophia Shane | Director of Investor Relations | `Sophia-Shane.png` |
| Peter Damouni | Director | (asset) |
| Rory Godinho | Director | `2-3.png` |

Bio template: ~120-180 word paragraph emphasizing capital-markets experience, prior public-company roles, and credentials. (Full bios captured in indexed source `luca-mining-leadpage`.)

### Section 10 — Luca in the News
- H4 eyebrow: `THE TEAM` (note: source page uses "the News" as H2 here)
- H2: `LUCA IN THE NEWS`
- 2-card press grid (each card: header image + date + headline link):

| Date | Headline | Image |
|---|---|---|
| September 18, 2025 | Luca Mining Announces Grant of Stock Options and Restricted Share Units | `Cloudy-site-from-drone.webp` |
| September 8, 2025 | Luca Mining Intersects 14 metres of 7 g/t Gold at Tahuehueto Mine, Durango, Mexico | `Tractor-inside-Mine-Dark.webp` |

CTA at bottom: `Download Research Report`

### Section 11 — Luca Stock Chart
- H2: `LUCA STOCK CHART`
- TradingView embed widget for `TSX.V: LUCA` (LeadPages: use embed/iframe block with TradingView ticker tape or symbol overview widget)
- Footnote link: "Track all markets on TradingView" → tradingview.com

### Section 12 — Join Our Journey (closing CTA section, dark navy bg)
- Background: dark navy `#1C2B38`
- H1: `JOIN OUR JOURNEY`
- H4 subline (teal): `Luca Mining offers a once-in-a-lifetime opportunity in the mining sector.`
- Inline newsletter signup (single email field + button), or repeat of the main lead form

### Section 13 — Footer
- Brand mark
- Privacy Policy link → `/privacy-policy/`
- Cookie consent banner (Manage Consent / Functional / Statistics / Marketing toggle group)
- Standard publisher disclosure: "Distributed by Market One Media Group" (visible in form consent text)

## 4. Global CTA pattern
- Single repeating CTA across the page: `Download Research Report` (yellow `#FFEE02`)
- All instances anchor to `#maincta` (the lead form in section 4)
- CTA appears at: hero, end of stat block, end of company section, end of two-assets section, in news section, in stock chart section. Roughly **6 CTA placements on the page**, all funneling to one form.

## 5. Asset inventory (key files to download)

All assets live under `https://invest.profitandsense.com/luca-mining/wp-content/uploads/sites/5/`.

**Hero / decorative photos (.webp):**
- `2025/07/Luca-Employees-in-Mine.webp` (OG image, hero candidate)
- `2025/07/Value-Prop-1.webp`, `Value-Prop-3.webp` (stat block)
- `2025/07/3-guys-1-luca.webp` (form section side photo, executives)
- `2025/07/Drone-footage-industy.webp`, `Orange-mountain-drone-footage.webp`, `Cloudy-site-from-drone.webp`, `Tractor-inside-Mine-Dark.webp` (background imagery)

**Mine maps:**
- `2025/07/campo-map-1024x721-1_result.webp`
- `2025/07/tahuehueto-map-1024x721-1_result.webp`

**Reason icons (~105×100):**
- `2025/06/16.png`, `17.png`, `20.png`, `31.png`, `32.png`, `33.png`

**Headshots:**
- `2025/06/Dan-Barnholden.png`, `Lisa-Dea.png`, `Sophia-Shane.png`, `2-3.png` (Rory Godinho), plus other team/director PNGs

**Brand mark:**
- `2025/06/LUCA_Logo_PantoneCMYK.png`

**Decorative:**
- `2025/06/circle-flags-luca.png` (vertical flag column, ~100×333)

Full image inventory (52 visible images) is captured in `/tmp/luca-scrape/dom-1280.json` — `images` key.

## 6. Reference screenshots

Captured at three breakpoints (Playwright, full-page):

| Path | Viewport | Size |
|---|---|---|
| `/tmp/luca-scrape/1280-fold.jpg` | 1280×900 above-fold | ~110 KB |
| `/tmp/luca-scrape/1280-full.jpg` | 1280 width full-page | ~734 KB |
| `/tmp/luca-scrape/768-fold.jpg`  | 768×1024 above-fold | |
| `/tmp/luca-scrape/768-full.jpg`  | 768 width full-page | |
| `/tmp/luca-scrape/375-fold.jpg`  | 375×812 above-fold | |
| `/tmp/luca-scrape/375-full.jpg`  | 375 width full-page | |

Move these into `cro-system/docs/competitor-references/luca-mining/` if you want them in the repo.

## 7. Implementation notes for LeadPages

- **Template choice:** Single long-form lead-gen template, not a multi-page funnel. The entire conversion path is one form, six anchor links.
- **Sticky CTA:** Consider adding a sticky `Download Research Report` button (yellow) in the top-right that anchors to `#maincta` on scroll. Increases click-through on long pages.
- **Form handler:** Live page uses Brevo (Sendinblue). LeadPages will use its native form integration; map fields to LeadPages → CRM/email integration of choice (HubSpot, Mailchimp, ConvertKit, etc).
- **Privacy / consent:** Privacy Policy link must point to your own legal page. Cookie consent banner is built-in to LeadPages — enable.
- **Fonts:** Add Google Fonts integration for **Oswald** (headings) and **Manrope** (body).
- **Section blocks:** Most sections are 2-column or 3-column with image left/right and copy on the other side. LeadPages "Two Column" and "Three Column" blocks map directly.
- **Stock chart:** Use LeadPages "Embed HTML" block with TradingView's symbol overview widget code.
- **Mobile:** Page collapses cleanly to single column on 375px. No bento, no asymmetric grids — straightforward stacked sections.

## 8. Captured raw data (sandbox paths)

| File | Content |
|---|---|
| `/tmp/luca-scrape/dom-1280.json` (28 KB) | Full DOM extract: meta, fonts, palette, sections, images, forms, CTAs |
| `/tmp/luca-scrape/structure.md` (15 KB) | Human-readable structure dump from the DOM extract |
| Indexed source `luca-mining-leadpage` (75 sections, 25 KB) | Searchable full text via `ctx_search` |

To pull any additional copy I haven't quoted in this spec, run:
```
mcp__plugin_context-mode_context-mode__ctx_search(queries: ["..."], source: "luca-mining-leadpage")
```

---

# Appendix A — Per-Section Reference Screenshots

Captured 2026-05-10 at 1280×900 viewport (per-section clips), plus 1280/768/375 full-page snapshots.
Files live alongside this spec at `./luca-mining/screenshots/`.

**Important:** the live page has more granular sub-sections than this spec captures (e.g. *Discover What Drives Luca*, *PROJECTS OVERVIEW*, *Mexico: A Premier Mining Jurisdiction*, *THE INDUSTRY*) which appear in the screenshot inventory below. Use these as additional layout references when building.

## Hero (3 viewports)

| Viewport | File |
|---|---|
| Desktop 1280 | ![Hero 1280](./screenshots/00-hero-1280.jpg) |
| Tablet 768 | ![Hero 768](./screenshots/00-hero-768.jpg) |
| Mobile 375 | ![Hero 375](./screenshots/00-hero-375.jpg) |

## Section-by-section captures (in document order)

| # | Section / heading | Screenshot |
|---|---|---|
| 01 | H1 — Mexico's Polymetallic Powerhouse (full hero block) | ![](./screenshots/01-mexico-s-polymetallic-powerhouse.jpg) |
| 02 | Stat 1 — Gold Equivalent (100,000 oz) | ![](./screenshots/02-gold-equivalent.jpg) |
| 03 | Stat 2 — Invested ($500M+) | ![](./screenshots/03-invested.jpg) |
| 04 | Stat 3 — Debt-Free By (2026) | ![](./screenshots/04-debt-free-by.jpg) |
| 05 | Eyebrow — INVEST IN LUCA | ![](./screenshots/05-invest-in-luca.jpg) |
| 06 | Lead form — Download Research Report | ![](./screenshots/06-download-research-report.jpg) |
| 07 | Eyebrow — THE COMPANY | ![](./screenshots/07-the-company.jpg) |
| 08 | H2 — Mining Success, Delivering Value | ![](./screenshots/08-mining-success-delivering-value.jpg) |
| 09 | Diversified Polymetallic Production blurb | ![](./screenshots/09-diversified-polymetallic-production.jpg) |
| 10 | A Strong Foundation (3 badges) | ![](./screenshots/10-a-strong-foundation.jpg) |
| 11 | Eyebrow — REASONS TO INVEST | ![](./screenshots/11-reasons-to-invest.jpg) |
| 12 | H2 — Why Invest in LUCA Mining? | ![](./screenshots/12-why-invest-in-luca-mining.jpg) |
| 13 | Reason 1 — Strong Production Growth | ![](./screenshots/13-strong-production-growth.jpg) |
| 14 | Reason 2 — Diversified Metals Portfolio | ![](./screenshots/14-diversified-metals-portfolio.jpg) |
| 15 | Reason 3 — De-risked Operations | ![](./screenshots/15-de-risked-operations.jpg) |
| 16 | Reason 4 — Exploration Upside | ![](./screenshots/16-exploration-upside.jpg) |
| 17 | Reason 5 — Financial Strength | ![](./screenshots/17-financial-strength.jpg) |
| 18 | Reason 6 — Valuation Opportunity (sixth reason now identified) | ![](./screenshots/18-valuation-opportunity.jpg) |
| 19 | H2 — Discover What Drives Luca | ![](./screenshots/19-discover-what-drives-luca.jpg) |
| 20 | Sub-section — PROJECTS OVERVIEW | ![](./screenshots/20-projects-overview.jpg) |
| 21 | H2 — Two High-Value Assets Driving Growth (Campo + Tahuehueto split) | ![](./screenshots/21-two-high-value-assets-driving-growth.jpg) |
| 22 | Eyebrow — THE LOCATION | ![](./screenshots/22-the-location.jpg) |
| 23 | H2 — Mexico: A Premier Mining Jurisdiction | ![](./screenshots/23-mexico-a-premier-mining-jurisdiction.jpg) |
| 24 | Eyebrow — THE INDUSTRY | ![](./screenshots/24-the-industry.jpg) |
| 25 | H2 — Global Demand for Our Metals (Gold/Silver, Zinc & Lead, Copper) | ![](./screenshots/25-global-demand-for-our-metals.jpg) |
| 26 | H2 — Luca in (the News, split header) | ![](./screenshots/26-luca-in.jpg) |
| 27 | H2 — the News (PR card grid) | ![](./screenshots/27-the-news.jpg) |
| 28 | Eyebrow — THE TEAM | ![](./screenshots/28-the-team.jpg) |
| 29 | H2 — Leadership: A Proven Team Driving Success | ![](./screenshots/29-leadership-a-proven-team-driving-success.jpg) |
| 30 | Sub — Board of Directors | ![](./screenshots/30-board-of-directors.jpg) |
| 31 | Director — Peter Damouni | ![](./screenshots/31-peter-damouni.jpg) |
| 32 | Director — Rory Godinho | ![](./screenshots/32-rory-godinho.jpg) |
| 33 | Director — Ruben Alvidrez Ortega | ![](./screenshots/33-ruben-alvidrez-ortega.jpg) |
| 34 | Director — Neil O'Brien | ![](./screenshots/34-neil-o-brien.jpg) |
| 35 | Director — Phil Brumit Sr. | ![](./screenshots/35-phil-brumit-sr.jpg) |
| 36 | Director — David Rhodes | ![](./screenshots/36-david-rhodes.jpg) |
| 37 | Sub — Management Team | ![](./screenshots/37-management-team.jpg) |
| 38 | Mgmt — Dan Barnholden (CEO) | ![](./screenshots/38-dan-barnholden.jpg) |
| 39 | Mgmt — Ramon Perez | ![](./screenshots/39-ramon-perez.jpg) |
| 40 | Mgmt — Lisa Dea (CFO) | ![](./screenshots/40-lisa-dea.jpg) |
| 41 | Mgmt — Ramon Mendoza Reyes | ![](./screenshots/41-ramon-mendoza-reyes.jpg) |
| 42 | Mgmt — Sophia Shane (Director of IR) | ![](./screenshots/42-sophia-shane.jpg) |
| 43 | Mgmt — Israel Munoz | ![](./screenshots/43-israel-munoz.jpg) |
| 44 | Mgmt — Adam Melnyk | ![](./screenshots/44-adam-melnyk.jpg) |
| 45 | Mgmt — Paul Gray | ![](./screenshots/45-paul-gray.jpg) |
| 46 | H1 — Join Our Journey (closing CTA) | ![](./screenshots/46-join-our-journey.jpg) |
| 47 | Stat — TSX-V: LUCA | ![](./screenshots/47-tsx-v-luca.jpg) |
| 48 | H2 — Luca Stock Chart (TradingView embed) | ![](./screenshots/48-luca-stock-chart.jpg) |

## Full-page captures (3 viewports)

| Viewport | File |
|---|---|
| Desktop 1280 (full scroll) | ![](./screenshots/99-fullpage-1280.jpg) |
| Tablet 768 (full scroll) | ![](./screenshots/99-fullpage-768.jpg) |
| Mobile 375 (full scroll) | ![](./screenshots/99-fullpage-375.jpg) |

## Sections discovered in screenshot pass that were NOT in v1 IA

These should be added when the LeadPages build is scoped:

- **Discover What Drives Luca** (Section 19, H2)
- **PROJECTS OVERVIEW** (Section 20, H3 eyebrow)
- **THE LOCATION** + **Mexico: A Premier Mining Jurisdiction** (Sections 22-23) — country-level pitch on Mexico as a mining-friendly jurisdiction
- **THE INDUSTRY** (Section 24, H3 eyebrow) — sets up the metals demand block

Total leadership team captured: 8 management + 6 board directors = 14 people. The v1 IA undercounted; full headcount is in the screenshot list above.
