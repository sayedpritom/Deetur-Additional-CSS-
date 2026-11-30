# Deetur Additional CSS

Backup of the custom stylesheet that powers the design of [deetur.com](https://deetur.com).

The whole design refresh lives in one file, `Additional-Style.css`, which is pasted into WordPress's **Additional CSS** box. It replaces all earlier custom CSS. No page content or layout was changed in Elementor, so pages can still be edited there as normal.

| | |
|---|---|
| **Site** | deetur.com (Deetur LIVE: security cameras, live monitoring, mobile trailers, speed trap cameras) |
| **Platform** | WordPress + Elementor |
| **Theme** | Creote |
| **Cache / optimisation** | Seraphinite Accelerator |
| **Where the CSS goes** | Appearance → Customize → Additional CSS |

---

## Install or restore

1. In WordPress, go to **Appearance → Customize → Additional CSS**.
2. Select everything in the box and replace it with the full contents of `Additional-Style.css`.
3. Click **Publish**.
4. Go to **Seraphinite → Operate** and click **Delete cache**.
5. Check the site in a private/incognito window on desktop and on a phone, so you're not seeing an old cached copy.

> Always paste the **whole** file. The rules depend on each other, and pasting part of it can leave pages half-styled.

---

## What the stylesheet does

### Site-wide design system

- **Brand tokens** as CSS variables: red `#fd0000`, blue `#1569d5`, navy shades, text colours.
- **Textured light sections.** Each section has its own subtle background texture (street map, honeycomb, blueprint grid, camera-screen wall, road lanes, contour lines, dots, brush strokes) with a soft red glow at top-left and blue at bottom-right.
- **Dark sections with depth:** grid texture, glows and framed photos.
- **Premium cards:** white cards with a red-to-blue gradient border, consistent corners and soft shadows.
- **Matching icons.** Generic stars were replaced with drawn SVG icons that match each heading (cameras, monitors, trailers, speedometers, map pins, shields and more). Icons are inline data-URI SVGs used as CSS masks, so no extra files are loaded.
- **Framed, tagged photos**, with gradient offset frames and short tags such as "Live · 24/7", "Local Arizona team" and "Active deterrence".
- **FAQ accordions** with clear open and closed states.
- **Branded page loader.**

### Page by page

| Page | Highlights |
|---|---|
| Home | Intro card, use-case icon cards, service rows with framed photos, review cards, contact details beside the form, brush swoosh under "EVENT" in the hero |
| Services | Numbered services (01–04) with icon tiles, tagged photos, textured light rows in cards, glass closing card |
| Security Cameras & Installation | Benefit icon rows, numbered "what's included" cards, glowing step timeline, industries card |
| Live Video Monitoring | Advantages panel, numbered how-it-works cards, client story card, icon steps |
| Mobile Security Trailer | Framed hero, use-case columns, benefit rows, rental options, client story, steps |
| Speed Trap Cameras | Deeper hero, icon benefit cards, statistic cards, how-it-works card |
| Pricing | Light background kept, honeycomb texture, package cards with aligned prices, features and buttons |
| Get a Quote | Form in a clean card with reasons beside it |
| Request Footage | Dark form side with a neat grid and aligned yes/no rows; bright info side with icon contact cards |
| About Us | Intro card on a blueprint texture, service icon rows, framed photos, owner story on a glass panel |
| Client Reviews, FAQ | Bright pages with their own textures, even card grids |
| Blog | Consistent post cards |
| City pages | Street-map intro card, services on a glowing timeline, icon "why choose" cards (icons follow each city's headings), nearby areas as map-pin chips, closing card with a shield graphic |

### Phones, tablets and responsive fixes

- Audited at **360, 393, 768, 1024, 1288, 1440, 1920 and 2576 px**: no sideways scrolling, no clipped text, and nothing touching the screen edges.
- **Entrance animations are off below 1025 px.** Seraphinite delays Elementor's script on mobile, which left animated sections invisible for 10–30 seconds until the visitor scrolled. Desktop keeps its animations.
- **The "Need security patrols?" ribbon** is restored above the mobile header (the theme hides the desktop header below 993 px), with spacing around the button.
- **Mobile logo:** the sharp SVG version, 25% smaller on phones.

---

## How the file is organised

The file is split into numbered sections, each with a comment header (for example `/* ---------- 12d. City pages ... */`). Search for a section number to jump to it.

| Section | Contents |
|---|---|
| Top | Brand variables and the mobile "no entrance animations" fix (kept near the top so it loads with the page) |
| 1–11 | Global design system: typography, buttons, cards, sections, icons, FAQ, forms |
| 12, 12b–12e | Page-specific blocks: Pricing, Reviews and FAQ, Request Footage, City pages, About and Services |
| 13–15 | Blog, footer and other shared areas |
| 16, 16b–16g | Responsive passes and phone fixes: header logo, patrol ribbon, "EVENT" swoosh |
| 17 | Page loader |

---

## Notes for editing

- **Page-specific rules are scoped with `body.page-id-XXXX`.** Elementor reuses element IDs across pages, so a rule for one page could otherwise hit another.
- **Dark-section rule:** the prefix `body:not(.page-id-8342):not(.page-id-8358):not(.page-id-8661):not(.page-id-8978, .page-id-8816, .page-id-12)` must keep exactly four `:not()` groups. Adding more raises the specificity and turns the Pricing page dark.
- **Theme quirks handled:** Creote hides `<br>` below 1024 px (restored on specific widgets) and caps paragraphs at `78ch` (overridden where cards need full width).
- **SVG data URIs:** `#` must be written as `%23`, or the texture or icon silently fails to render.
- **Seraphinite** splits this CSS into an inlined "critical" part and a deferred part. After any change, always **Delete cache**.

### Page IDs

| Page | ID | Page | ID |
|---|---|---|---|
| Home | 7 | Client Reviews | 8816 |
| Services | 6909 | FAQ | 12 |
| Security Cameras | 7658 | Contact | 7919 |
| Live Monitoring | 7528 | Privacy | 8342 |
| Mobile Trailer | 7774 | Terms | 8358 |
| Speed Trap | 8152 | Sitemap | 8661 |
| Pricing | 6952 | Phoenix | 7940 |
| Get a Quote | 8393 | Scottsdale | 8020 |
| Request Footage | 7863 | Glendale | 8037 |
| About | 6443 | San Tan Valley | 8057 |
| | | Tucson | 8071 |
| | | Flagstaff | 8088 |

---

## Content items to fix in Elementor (not CSS)

CSS can't change these; they need editing in Elementor or theme options:

- The closing heading on Scottsdale, Glendale, San Tan Valley and Flagstaff says "Phoenix".
- Scottsdale's nearby-areas list includes Scottsdale and is headed "Greater Phoenix".
- The Request Footage email link reads `equest@deetur.com` (missing the "r").
- The Google review button on Client Reviews links to `//`.
- Set the mobile/sticky logo to the SVG in Creote → Theme Options. The CSS currently swaps it in.
- The pop-up side panel still shows Creote's placeholder logo.

---

Designed and maintained by Sayed.
