# KRAIL Website — context for Claude

A working file for anyone (human or Claude) editing this site. Read before
making changes. Rules below are derived from real iteration with Karan —
some are zero-tolerance, others are strong defaults.

---

## 1. Brand identity

- **Name:** KRAIL® (registered trademark — Karan owns it).
- **Wordmark logo:** the literal text `KRAIL` in **Roboto Black 900**, no
  square icon, no mark beside it. The "K-square" badge is **not** the logo —
  never reintroduce it.
- **`®` placement:** small superscript `0.58em`, opacity 0.85, beside the
  brand wordmark. Use sparingly — once prominently per page is enough
  (nav + footer copyright is the convention).
- **Hashtag:** `#LET'S KRAIL` (with apostrophe, with space, ALL CAPS, **bold
  italic**, tightened `word-spacing: -0.18em`). It is treated as a
  hashtag-style accent, not a wordmark replacement.
- **Tagline:** `Ride the rail without fail.` — punchline always italic
  pink with the marker squiggle under "without fail."
- **Greeting line:** `Hello Sydney,` opens the hero. Refined italic display,
  not a hand-printed font (Patrick Hand is **out** — read kiddish).

---

## 2. Copy rules — zero tolerance

| Forbidden | Why | Use instead |
|---|---|---|
| Em dash `—` anywhere user-visible | Karan's voice rule | Rephrase to a period or comma. Never swap in a middle dot. |
| Middle dot `·` (and `•`, `‧`, `∙`) anywhere user-visible | Karan's voice rule. Reads as filler punctuation and prints badly in feeds, titles and share cards. | Break the sentence, use a comma, or draw the separator as an element (`<span class="sep"></span>` renders a small square in `--accent`). Applies to meta rows, page titles, `<title>` tags and social card text too. |
| Competitor names: `TripView`, `Opal Travel`, `Google Maps`, `Citymapper`, etc. | We never bash competitors | Refer generically: "other transit apps", "the official ones" |
| Tech jargon: `Compose`, `Kotlin`, `Multiplatform`, `OLED`, `Vector`, `Sub-second`, `Open source on GitHub`, `IDFA`, `SDK` | Marketing site, not a dev page | Consumer-friendly: "Available on iPhone & Android", "Lightning fast", "Smooth" |
| Founder personal details: `1-bedroom flat`, `paid for in long blacks`, `no investors`, sleeping habits, etc. | Not for the website | Stick to the public founder line: "Built by one Sydney commuter" |
| Internal/private analytics: `12.6× reopens`, `67% Android dark mode`, `2,204 saved trips`, `175 daily savers`, BigQuery numbers | Don't share private data | Use coverage numbers: `5 modes`, `6+ Park & Ride stations`, `24/7 TfNSW data` |
| `Stays free forever`, `Anything free today stays free forever` | Avoid promising forever-free | Just say `Free* for now` with the asterisk (no end date, decided 2026-12-15) |
| Price or ads **anywhere in the Journal**: `free`, `Free until December 2026`, `no ads`, `ad-free`, in posts, endings, summaries or share text | Karan's rule, 21 Sep 2026: the Journal never sells. "never say free in blog post or about ads" | Say what KRAIL does for the trip, and stop: "Plan your public transport trips with KRAIL." Free as a fact about the trip is fine (a free shuttle, 18 hours of free parking, under fives travel free). Enforced by `SELLING_RULES` in `tools/gates.mjs`. |
| Bashing language: `looks like 1995`, `looks like Windows 95` | Reframe positive | "Sydney commuters deserve a modern way to ride" |
| Feature H3 with multi-word italic highlights (e.g. `<em>shouldn't hurt your eyes.</em>`) | Hard to scan; squiggle gets too wide | **1-2 words MAX inside `<em>`**. Headlines stay short, only the punch word is highlighted. Examples: `One tap. You're <em>going.</em>` · `Live parking, before the <em>driveway.</em>` · `Walk out the right <em>exit.</em>` |
| Anything that doesn't pass the **commuter test** (would a non-tech Sydney commuter on the train instantly relate?) | Site fails its audience | Every headline, sub-line, stat, tip and feat-meta must describe a **scenario the commuter has lived** (Tallawong parking, the wrong exit at Town Hall, half-asleep at 6am, etc.) or a **benefit they want** (one tap, never re-typing, knowing before you leave). No abstractions. No app-internals. No "feature counts". |
| **Marketing fluff** instead of real pain | Reads as generic SaaS | Every section must name a **real problem** the user has actually felt: the parking lottery at Tallawong, walking out the wrong exit at Town Hall, not knowing if the bus is 3 minutes or 15, opening 3 apps to plan one trip, getting on the wrong platform. Reframe every claim around the pain it removes — not the feature it ships. |

### Asterisks (always use these exact lines)

- `*Free for every Sydney commuter for now.`
- `*No ads during launch period.`

These are **landing page only**, never in the Journal (see the price rule above). The `*Free` and `*No ads` claims are the only place asterisks appear. They live in **one place** on the page — currently the CTA section. Don't duplicate them in the footer.

---

## 3. Visual / design rules

### Colours

- **Primary brand:** bright pink `#FF2F8F` + bright cyan `#1ADBFF`. Use
  these subtly — never as dominant page background.
- **Mode colours** (per Sydney transport mode, never override):
  | Mode | Hex |
  |---|---|
  | Train | `#F6891F` |
  | Metro | `#009B77` |
  | Bus | `#00B5EF` |
  | Ferry | `#5AB031` |
  | Light Rail | `#E4022D` |
  | Coach | `#742282` |
- **Per-section accent.** Set `--accent` at the section/block level so
  eyebrow, h2 em, squiggle, FAQ +/- icons, etc. all inherit. Each section
  rotates through mode colours so pink isn't everywhere:
  - Stats → bus blue
  - Features intro → metro teal
  - Saved Trips block → barbie pink
  - Park & Ride block → **metro teal**, see the station rule below
  - Map block → metro teal
  - Real-time block → bus blue
  - Testimonials → ferry green
  - Founder → coach purple
  - FAQ → light rail red
- **The station picks the colour.** When a block, post or line is *about*
  a specific station, it takes that station's mode colour, whatever the
  section rotation would otherwise say. **Tallawong is Metro, so anywhere
  Tallawong is the subject it reads metro teal, never train orange.** Same
  for Kellyville and Bella Vista. This is why the Park & Ride block is
  teal: it leads on Tallawong at 7:05.
  - On the landing page, set `--accent` on the block and match the eyebrow.
  - In the Journal, use `tone:` in frontmatter. It overrides the `series`
    default, so a `things-to-do` post about the metro still reads teal.
    Valid: `train`, `bus`, `metro`, `ferry`, `coach`, `lr`, `pink`. An
    unknown value fails the build rather than silently falling back.
- **Body background.** ONE continuous soft pink/blue radial-gradient blob
  layer on `<body>`. No per-section blob `::before` (causes visible seams).
  Opacity ≈ 0.16–0.22 — ambient, not dominant.

### Mode icons (T M B F L C circles)

- **Always full alpha** — never `opacity < 1` even on small viewports.
- **White ring** (`2.5px solid #fff`) around each circle in the footer
  pill row.
- They appear as floating decoration in the hero (above the fold,
  staying clear of H1 text) and in the footer. They are NOT used as a
  labeled strip with words ("Train · on the track…") — that read poorly.

### Stamp pattern (Sumi-style)

Used everywhere a button sits: nav CTA, store buttons, email pill,
social stamps, FAQ open border, hero eyebrow chip, stat cards.

```
border: 2px solid var(--ink);
border-radius: 0;                /* sharp corners */
background: var(--ink);
color: #fff;
on hover:  transform: translate(-3px, -3px);
           box-shadow: 6px 6px 0 var(--accent-or-pink);
on active: transform: translate(0, 0);
           box-shadow: 3px 3px 0 var(--accent-or-pink);
```

Never use blurry drop-shadows or "glow halos" on buttons — looked yuck.

### Squiggle underline

Hand-drawn marker-pen squiggle under every italic accent word. Two
overlaid SVG paths (bold under-layer + thin top layer), draws in via
`stroke-dasharray` on `IntersectionObserver` viewport entry. Colour
follows `var(--accent)`.

### Hero icons positioning

Icons must stay **clear of the H1 reading zone**. Safe positions are
(approx % of `.hero` bounds):
- Right column: `top: 4–60%`, `left: 50–96%` or `right: 4–10%`
- Left edges only at `left: 0–2%` (peeking from screen edge)
- Never `left: 4–22%` between rows 20%–60% (overlaps H1)

### Animations

- Footer `LET'S KRAIL` — circular rainbow sweep with white sheen peak,
  left → right direction, 12s loop, glass halo. **Never static.**
- Mode pills — wobble dance on hover (rotate ±10°, scale 1.05–1.10).
- Heart `♥` next to the "Built with" line — heartbeat pulse, click
  for random tagline (easter egg).
- Tagline rotator — context-aware (time of day + day of week + active-
  shipping signals). **Don't** include "Built X days ago" — reads "old".
- All animations must respect `prefers-reduced-motion: reduce`.

---

## 4. Content sources

| What | Pull from |
|---|---|
| Privacy policy | `privacy-policy/index.html` is the source of truth, served at `https://www.krail.app/privacy-policy`. Editing rules + release checklist: `docs/PRIVACY.md` |
| Disclaimer text | The exact paragraph Karan provided — see `index.html` footer |
| Social URLs | `KRAIL/social/state/.../KrailSocialType.kt` (LinkedIn, Instagram, X, Threads, TikTok, Facebook, Reddit) |
| Store URLs | `KRAIL/feature/.../ReferFriendManager.kt`: iOS `apps.apple.com/.../id6738934832`, Android `play.google.com/store/apps/details?id=xyz.ksharma.krail` |
| Theme tag lines | `KRAIL/taj/.../KrailThemeStyle.kt` — the per-mode catchphrases used in feature blocks |
| Mode colour values | `KRAIL/taj/.../theme/Color.kt` (`train_theme`, `bus_theme`, etc.) |
| Tested copy / testimonials | `KRAIL-Marketing/testimonials/testimonials.md` (verbatim, edit only to remove competitor names) |

**Always check the KRAIL app code, not your memory** — colours and URLs
have changed before.

---

## 5. Trademark / asset usage

### Safe to use on the site

- Single-letter mode pills (T / M / B / F / L / C) on coloured circles —
  letters aren't copyrightable, colours aren't copyrightable.
- TfNSW open-data colour palette (sourced from `KrailColors.kt`).
- Sydney station names in copy ("Tallawong", "Town Hall", "Wynyard", etc.).
- Generic mode names ("Train", "Metro", "Bus", "Ferry", "Light Rail").
- The "unaffiliated with TfNSW" disclaimer (mandatory — see footer).

### Photographs of the real world are fine, signage included

**A photo of a real place may show whatever is actually there**, including
TfNSW and Metro signage, the Park & Ride sign, the vacant-spaces counter, a
station nameplate with the M roundel beside it, a wayfinding board. Photograph
the world as it is. We are not claiming those marks, we are showing a place
that has them in it.

The line is **use as branding versus presence in a photograph**:

| Fine | Not fine |
|---|---|
| A photo of the station entrance with the nameplate and roundel in frame | Lifting that roundel out and putting it in our nav, footer or a feature block |
| A carpark photo with the branded Park & Ride sign in it | Rebuilding that sign as a graphic, or using their logo as a section icon |
| A departures board on a platform, their livery included | Any layout that reads as though they made or endorsed this site |

The disclaimer in the footer is what keeps this honest, so it stays.

Still applies inside a photo: no claim of partnership or endorsement, and do
not caption a photo so it reads as their voice.

### Never put on the site

The rules below are about **marks we place ourselves**, as design elements,
icons or graphics. They are not about what happens to be standing in a
photograph, see above.

- TfNSW logo or wordmark used as an element of our own design
- NSW Government logo or any state-government mark used the same way
- Sydney Trains / Sydney Metro / Opal wordmarks or branded service names in
  our copy
- The **official numbered line shields** (T1/T2/T3 with their specific
  shape, gradients, white outlines). The current generic "T2" letter on
  a coloured circle is fine — importing the actual TfNSW shield SVG is not.
- Any claim of partnership, endorsement, or affiliation with TfNSW.
- **Phrasing that reads as the network itself**, not as someone writing
  about it. `Stories from the Sydney rail`, `the Sydney rail network`,
  `Sydney's rail network` all imply an operator voice. Write from the
  commuter's side instead: `the Sydney commute`, `catching the train`,
  `riding across Sydney`.

#### Exact strings, and what to write instead

Enforced by the legal gate. Applies to visible copy, `<title>`, meta
descriptions, OG and share card text, image alt text, and **JSON-LD**,
which is what answer engines quote back.

| Never | Write instead |
|---|---|
| `T2 Leppington and Inner West Line`, `T1 Western Line`, and every other full line name | `the T2 line`, `the T1 line`. Bare line codes are fine, the branded name is not |
| `Opal`, `Opal fare`, `Opal card` | `fare`, `off-peak fare`. The number is the fact, the brand is not |
| `Sydney Trains`, `Sydney Metro`, `NSW TrainLink` | `the train`, `the metro`, generic mode names |
| `Transport publishes`, `Transport says`, or any phrasing making TfNSW the subject of our sentence | `the public transport data feed`, `published open data` |
| `Sydney rail`, `the rail network` | `the Sydney commute` |

**Allowed, do not "fix" these:** station names, bare mode letters and line
codes, generic mode names, `Park & Ride`, the TfNSW colour values, and the
mandatory disclaimer, which has to name TfNSW to work.

**Citation exception.** A source being cited and linked may be named by
its real publisher, including `Transport for NSW`. Naming what you cite is
referencing, not brand use, and hiding it makes the citation weaker for
both readers and answer engines. This exception covers the sources block
only, never body copy or headings.

### Images: cleared, registered, credited

**Zero tolerance.** An image goes on the site only when we are legally
allowed to publish it and the credit is on the page. Otherwise we do not
use it. No "ship it and clear the licence later" state, because shipping
is the part that matters. If the choice is an uncleared image or no
image, it is **no image**.

- `images/CREDITS.json` is the register. Every published image has an
  entry with `licence` and `creator`, plus `source` and `licenceUrl` for
  anything we did not make.
- Own work needs an entry but no visible credit. **Third-party work needs
  the credit visible on the page**, naming the creator and the licence.
  Attribution that lives only in a JSON file is not attribution.
- Never hotlink. Copy the file into `images/` and serve it ourselves.
- A generated image is never used as a documentary photo of a real,
  named, visitable place. If the credit would have to say "illustration",
  ask first.
- Enforced by the legal gate in `tools/gates.mjs`, which blocks a `ready`
  post and warns on a `draft`. Full field reference in `BLOG.md`.

#### People in images

**AI-generated people** may be used as **illustration** when they are labelled
as AI-generated, visibly and beside the image, not buried in a footer.

**Never** as a testimonial, review, customer or commuter presented as real.
A label does not repair that. The deception is that a person endorsed the
product when no person did, and a disclaimer does not undo it. Never place a
generated face beside a real person's quote either: it implies that face is
that reviewer, which is the same problem arrived at sideways. Our testimonials
are real reviews from real people, so this is exactly where the temptation is.

**Real photographs of people need that person's consent** before they go on a
public marketing site. Consent is a separate question from the licence, and
`images/CREDITS.json` does not capture it. "Own work" answers who took the
photo, not who agreed to appear in it.

`KRAIL-SHORTS/engine/public/personas/` mixes both, and the filenames are
identical in style: `mia/` and `dev/` are AI-generated, `operator/` and
`others/` are real people. Never take an image of a person from there without
confirming that specific file.

Good sources: Wikimedia Commons (check the licence per file, they vary),
and our own photos and app screen captures.

### Always include

- **Footer disclaimer** (verbatim, full screen-width, in the same dark
  footer area, with `Disclaimer` label in pink):
  > This app is not affiliated with or endorsed by Transport for New
  > South Wales (TfNSW). The data presented in this app is sourced from
  > public APIs and services provided by TfNSW, and while we strive to
  > ensure the accuracy and timeliness of the information, we cannot
  > guarantee it. Users should verify all information independently.
- **`®`** beside the wordmark on each page.

---

## 6. Pages

| Path | Purpose |
|---|---|
| `/` (index.html) | Marketing landing page |
| `/privacy-policy/` | Privacy policy (see `docs/PRIVACY.md` before editing) |

Anchors on `/`:
- `#top` — page top
- `#download` — store buttons in hero
- `#features` — feature blocks
- `#stats` — coverage numbers
- `#testimonials` — review marquee
- `#contact` — founder section (Karan + email)
- `#faq` — FAQ accordion

`Get the app` and store buttons auto-detect platform — iOS → App Store,
Android → Play Store, desktop/unknown → scroll to `#download`.

---

## 7. Layout / structure rules

- **Smart-sticky nav** — visible at top, hides on scroll-down past 200px,
  re-appears on scroll-up. Don't change to plain sticky or plain scroll.
- **Top hero padding** — small (`12px`) so the greeting + H1 sit up high.
  `align-items: start` on `.hero-grid` (not `center`).
- **Features section** — vertical stack of 4 alternating-side blocks.
  Each block has its own phone screen + `--accent` mode colour. **Never
  reintroduce the pinned-scroll/sticky version** — was too fragile.
- **Footer** — near-black `#0B0B0D` (not the warm brown). No dividers
  between sub-sections. Disclaimer sits inline in the same dark area
  with just the pink `Disclaimer` chip differentiating it (no separate
  band, no border-top, no background tint).

---

## 8. When in doubt

- **Match the app.** If the app does it (icon shape, colour, tagline),
  the site can do it.
- **Less pink.** Pink/blue are accents, never section backgrounds.
- **Solid text, gradient on accents only.** Headlines stay solid colour.
  Gradient is for the marker highlights and the giant `LET'S KRAIL`.
- **Stamp not glass.** Buttons are solid stamps with hard offset
  shadows. Liquid-glass blur was rejected.
- **Read like a marketing site, not a tech page.** A non-technical Sydney
  commuter is the audience.
