---
name: NRK News Video Podcasts
description: Editorial landing for five unofficial NRK news video-podcast feeds.
colors:
  newsprint-blue: "#eef5ff"
  press-ink: "#0a2343"
  marginal-gray: "#56565c"
  hairline-blue: "#b2cff5"
  cover-wash: "#d9e9ff"
  late-edition-navy: "#114f9d"
  pressroom-indigo: "#073b84"
  on-air-green: "#37b359"
typography:
  display:
    fontFamily: "Fraunces, 'Times New Roman', Georgia, serif"
    fontSize: "clamp(2.75rem, 9.5vw, 5.75rem)"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: "-0.025em"
    fontVariation: "'opsz' 144, 'SOFT' 60"
  headline:
    fontFamily: "Fraunces, 'Times New Roman', Georgia, serif"
    fontSize: "2.75rem"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.018em"
    fontVariation: "'opsz' 72, 'SOFT' 60"
  title:
    fontFamily: "Fraunces, 'Times New Roman', Georgia, serif"
    fontSize: "clamp(1.05rem, 1.6vw, 1.18rem)"
    fontWeight: 400
    lineHeight: 1.5
    fontVariation: "'opsz' 16"
  body:
    fontFamily: "Fraunces, 'Times New Roman', Georgia, serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
    fontVariation: "'opsz' 14, 'SOFT' 30"
  label:
    fontFamily: "Fraunces, 'Times New Roman', Georgia, serif"
    fontSize: "0.78rem"
    fontWeight: 600
    lineHeight: 1.55
    letterSpacing: "0.12em"
    fontVariation: "'opsz' 9"
  byline:
    fontFamily: "Fraunces, 'Times New Roman', Georgia, serif"
    fontSize: "0.98rem"
    fontWeight: 400
    lineHeight: 1.55
    fontVariation: "'opsz' 12"
rounded:
  pin: "3px"
  pill: "50%"
spacing:
  xs: "0.4rem"
  sm: "0.75rem"
  md: "1.25rem"
  lg: "2rem"
  xl: "3.5rem"
components:
  rule-hairline:
    backgroundColor: "{colors.hairline-blue}"
    height: "1px"
  rule-thick:
    backgroundColor: "{colors.press-ink}"
    height: "3px"
  cover:
    backgroundColor: "{colors.cover-wash}"
    width: "320px"
  action-primary:
    textColor: "{colors.late-edition-navy}"
    typography: "{typography.body}"
    padding: "0"
  action-primary-hover:
    textColor: "{colors.pressroom-indigo}"
  action-ghost:
    textColor: "{colors.press-ink}"
    typography: "{typography.body}"
    padding: "0"
  action-ghost-hover:
    textColor: "{colors.late-edition-navy}"
  status-dot:
    backgroundColor: "{colors.on-air-green}"
    rounded: "{rounded.pill}"
    size: "0.5em"
---

# Design System: NRK News Video Podcasts

## 1. Overview

**Creative North Star: "The Late Edition"**

A weekend newspaper masthead for five video feeds: Dagsrevyen, Dagsrevyen 21, Dagsnytt 18, Kveldsnytt and Nyhetsmorgen. The page evokes the colophon of a national broadcaster's late edition: quiet, editorially confident, Norwegian-public-service in its restraint. Fraunces variable serif carries everything from the hero italic through the small-caps labels. NRK's own `core-blue` tokens carry the colour. There is no marketing energy: no pill buttons, no gradients, no surfaces, no urgency.

What this system rejects, lifted directly from PRODUCT.md: SaaS-Dashboard / Vercel-Template-Look (pill buttons with drop-shadows, identical icon-heading-text card grids, gradient hero, system-font defaults), AI-Slop Landing pages (cyan/purple gradients, glow effects, gradient text headlines, glassmorphism), and Tech-Bro personal sites (mono-font everywhere, neon-on-dark, ASCII decorations). The newspaper idiom is welcome only when treated seriously, no faux-vintage filters, sepia textures, or paper-tear pastiche.

**Key Characteristics:**
- A single typographic family (Fraunces variable) doing every job
- A single chromatic commitment (NRK `core-blue` scale)
- Hairline rules and whitespace as the only structural devices, no cards, no surfaces
- Light and dark themes, both editorial, dark mode is not the default
- Five identical dispatch rows treated as one repeating editorial block, separated by hairlines

## 2. Colors

A two-axis palette: Late Edition Navy as the singular accent, NRK's neutral blues as the surface and rule system. Greens appear only at the pixel scale (one status dot).

### Primary
- **Late Edition Navy** (`#114f9d`): the working colour of the system. Date stamp in the meta-bar, every category label (Hovedsending, Senkveldssending, Debattsending, Nattsending, Morgensending), the primary action's resting text, and the player pieces on a cover (play ribbon, close button, error panel). Carries the entire chromatic load.
- **Pressroom Indigo** (`#073b84`): one step deeper in the NRK scale. Hover state of the primary action and of the player's close button only.

### Tertiary
- **On Air Green** (`#37b359`): the only non-blue chromatic in the system. A single 0.5em status dot in the meta-bar, surrounded by a 25%-opacity halo. Appears nowhere else.

### Neutral
- **Newsprint Blue** (`#eef5ff`): the page surface. NRK's `core-blue-50`, quietly tinted toward the brand hue, never pure white.
- **Press Ink** (`#0a2343`): body text and the thick masthead rule. NRK's `core-blue-900`, never pure black.
- **Marginal Gray** (`#56565c`): the meta-bar status text and the dispatch byline. The only neutral that isn't blue-derived. Sits comfortably alongside Press Ink because of NRK's own warm-neutral pairing.
- **Hairline Blue** (`#b2cff5`): the soft horizontal rules between dispatches. Strong enough to read, faint enough to disappear when squinted at.
- **Cover Wash** (`#d9e9ff`): placeholder colour shown if a cover image fails to load.

### Dark Mode
A mirror, not a darkening: the same NRK blue scale, inverted positions. Background becomes `core-blue-950` (`#061629`), text becomes `core-blue-50`, the primary accent moves up the scale to `core-blue-400` (`#649be2`) so it stays visible against deep navy. Dark mode is **not the default**, `prefers-color-scheme` decides.

### Named Rules
**The One Voice Rule.** Late Edition Navy is the only chromatic commitment of the page. It stands in for any other accent. Marketing-style multi-colour palettes are forbidden. If a new element needs visual prominence, it earns it via type weight or whitespace, not a new colour.

**The No-Pure-Black-or-White Rule.** Every neutral in the palette is tinted toward the NRK blue hue. `#000` and `#fff` are never used.

## 3. Typography

**Display & body font:** Fraunces (variable, with `opsz`, `wght`, `SOFT` axes), with `Times New Roman` and `Georgia` as serif fallbacks.
**Label font:** Same Fraunces, rendered with `font-variant-caps: all-small-caps` and tracking.
**Mono font:** None.

**Character:** A single voice across every type role. Variable axes do the work that font pairing usually does, `opsz: 144` and `SOFT: 100` give the masthead its display weight, `opsz: 9` flattens the small-caps labels into utility type. The italic axis makes "Nyheter" feel like a wordmark.

### Hierarchy
- **Display** (Fraunces 400 italic + 500, `clamp(2.75rem, 9.5vw, 5.75rem)`, line-height 0.95, letter-spacing -0.025em, opsz 144, SOFT 60-100): the masthead "Nyheter, on demand." Wraps between the two spans when they no longer fit on one line, never inside "on demand." (`white-space: nowrap`). Floor locks to the `--podcast-title-size` token.
- **Headline** (Fraunces 500 italic, `2.75rem` fixed, line-height 1, letter-spacing -0.018em, opsz 72, SOFT 60): each dispatch's title. Same size across all five dispatches. Anchored to `--podcast-title-size` so it can never grow larger than the masthead's floor.
- **Title** (Fraunces 400, `clamp(1.05rem, 1.6vw, 1.18rem)`, line-height 1.5, opsz 16): the masthead deck, the single paragraph below the hero.
- **Body** (Fraunces 400, `1rem`, line-height 1.55, opsz 14, SOFT 30): the colophon paragraphs. Default for prose.
- **Label** (Fraunces 600 small-caps, `0.78rem`, line-height 1.55, letter-spacing 0.12em, opsz 9): meta-bar date and status, dispatch category labels (Hovedsending et al.), the play ribbon on a cover. Always uppercase via small-caps, never via `text-transform: uppercase`.
- **Byline** (Fraunces 400 italic, `0.98rem`, line-height 1.55, opsz 12, color Marginal Gray): the small descriptive line under each dispatch title (Late night edition · daily at 11pm).

### Named Rules
**The Title-Floor Rule.** The masthead title and every podcast title are bound to the same CSS variable, `--podcast-title-size`. The masthead's `clamp` floor IS the podcast titles' fixed size. The page title can never visually shrink below the podcast titles below it.

**The One-Family Rule.** Fraunces is the only typeface, full stop. No system sans for buttons, no monospace for code or URLs. If a role appears that seems to need a second family, change the role.

## 4. Elevation

The system is **flat by intent.** No cards, no surfaces, no `box-shadow` on any structural element. Depth is conveyed only by typographic hierarchy and hairline rules.

### Shadow Vocabulary
- **Status halo** (`box-shadow: 0 0 0 0.18em color-mix(in oklch, var(--ok) 25%, transparent)`): a soft ring around the On Air Green status dot. Decorative-but-meaningful, it signals that the build pipeline is alive. Used nowhere else.

### Named Rules
**The Flat-By-Default Rule.** No drop-shadows on any container. No elevation tokens. If something needs to feel separate from its surroundings, it gets a hairline rule above and below, not a card.

## 5. Components

The component philosophy in one phrase: **refined and restrained.** Subscribe and Copy are text plus a chevron, the cover is the play button, every structural separator is a plain line, every container is invisible.

### Masthead
The page's identity. Italic + roman pair on one line at desktop, stacked at narrow viewports. **Type:** Display role (clamp 2.75-5.75rem). **Wrap:** between the two spans only, never inside "on demand." (`white-space: nowrap` on each span).

### Hairline Rule
- **Soft** (`hr.rule`): 1px Hairline Blue, 2rem (`--s-4`) margin top and bottom. Used between dispatches.
- **Thick** (`hr.rule.rule--thick`): Press Ink, 3px above the first dispatch and 2px below the last. Bookends the dispatch list. The margin is 3.5rem (`--s-5`) on the side of a cover and 2rem (`--s-4`) on the side of text, which evens out the leading that text brings along.

### Dispatch
Five identical rows, no lead/sub distinction, in this order:

| Title | Category label |
|---|---|
| Dagsrevyen | Hovedsending |
| Dagsrevyen 21 | Senkveldssending |
| Dagsnytt 18 | Debattsending |
| Kveldsnytt | Nattsending |
| Nyhetsmorgen | Morgensending |

Two-column grid, `auto 1fr` with a `2rem` gap. Cover left (320×180, 16:9), body right.
- **Cover:** `object-fit: cover` over the Cover Wash placeholder. Subtle `saturate(0.92) contrast(1.02)` filter at rest, lifts to `1.05/1.05` plus a `1.025` scale on hover. The scale runs 500ms on `cubic-bezier(0.2, 0.8, 0.2, 1)`, the filter 300ms on `ease`.
- **Body:** category label, title, byline, action row.
- **Mobile (`max-width: 620px`):** stacks to single column, cover spans full width at 16:9 with no max-width cap.

### Cover player
The whole cover is a button that plays the latest episode of its feed in place. Two pieces deviate from the rules in section 6: the frosted disc from the glassmorphism ban, the disc and the close button from the text-affordance rule. This describes the page as it is. The rules stay in force and the player is no model for new elements.
- **Ribbon:** a Late Edition Navy strip along the bottom edge with a `›` chevron and "Play latest episode" in the Label role. Once the feed is read, "latest" becomes "today's" or "yesterday's" where the publication date fits. Hidden at rest, slides up over 350ms on hover, on focus and while loading.
- **Touch (`hover: none`):** a centred 56px disc with a play triangle replaces the ribbon, because touch has no hover. Its background is the page colour at 20% opacity with a 12px blur. It is the only frosted element on the page.
- **Playing:** a video of the same size replaces the cover, one at a time. A 28px close button (Late Edition Navy, `3px` radius) sits in the top right corner, shown on hover and focus, and always on touch.
- **Error:** an italic message on Late Edition Navy fills the same area.

### Action (Subscribe / Copy)
Refined and restrained. Both actions are inline-flex with a leading `›` chevron, the text label, no icon. The chevron carries the affordance.
- **Layout:** `display: inline-flex`, `gap: 0.4em`, `align-items: center`. The chevron is lifted `translateY(-0.08em)` to compensate for U+203A sitting low against the cap height of the label.
- **Text:** Body role, weight 500, `font-variation-settings: "opsz" 12`.
- **Underline:** transparent at rest, fades to `color-mix(--accent 35%, transparent)` on hover via `text-decoration-color` transition (150ms). Underline applies to `.action__label` only, never under the chevron.
- **Primary** (Subscribe in Apple Podcasts): rests in Late Edition Navy, hovers to Pressroom Indigo.
- **Ghost** (Copy Feed URL): rests in Press Ink (`color: inherit`), hovers to Late Edition Navy.
- **Focus:** `outline: 2px solid var(--fg)` with `4px outline-offset` and a `3px border-radius` to round the outline corners.
- **Container `<a>`** has `text-decoration: none` so the global `a` rule does not double-stroke the link.

### Meta-bar
Top-of-page strip with date (left, Late Edition Navy) and status (right, Marginal Gray with On Air Green dot). `display: flex`, `justify-content: space-between`, baseline-aligned. Bottom-bordered with a 1px Hairline Blue. Label-role typography throughout (small-caps, tracked).

### Colophon
Footer paragraph stack, no max-width, uses the full container. Three `<p>` blocks: italic primary line about format, attribution paragraph (with two GitHub links), italic fineprint about copyright. No cards, no separator besides the thick rule above.

### Toast
Fixed-bottom copy confirmation with square corners. Background Press Ink, text Newsprint Blue (mode-flipped via `var(--fg)` / `var(--bg)`), italic, `padding: 0.6rem 1.2rem`. Slides up `0.4rem` and fades in over 220ms when triggered. Auto-dismisses after 1.8s. The only floating element on the page.

## 6. Do's and Don'ts

### Do:
- **Do** drive every chromatic decision through the NRK `core-blue` token scale. New colours come from the scale, not from outside it.
- **Do** use Fraunces variable axes (`opsz`, `wght`, `SOFT`, italic) to build hierarchy. A second typeface is forbidden.
- **Do** separate sections with hairline rules, not surfaces. The page has zero `box-shadow` on any structural element.
- **Do** anchor the masthead-floor and dispatch-title to the same CSS variable (`--podcast-title-size`). The relationship is the design.
- **Do** keep all interactions text-affordances. The chevron and the underline-on-hover are the entire visual vocabulary for "this is clickable".
- **Do** write Norwegian small-caps category labels (Hovedsending, Senkveldssending, Debattsending, Nattsending, Morgensending) where the content carries them. The bilingual surface is a feature.

### Don't:
- **Don't** use pill buttons, drop-shadows, gradient backgrounds, or any SaaS-Dashboard / Vercel-Template visual cues. PRODUCT.md rejects this look explicitly.
- **Don't** add cyan/purple gradients, glow effects, gradient text headlines, or glassmorphism. AI-Slop Landing patterns are out.
- **Don't** use mono-font, neon-on-dark, or ASCII decoration. The Tech-Bro personal-site idiom is rejected.
- **Don't** wrap a dispatch (or anything else) in a card with a background colour or `box-shadow`. Hairlines and whitespace do that work.
- **Don't** introduce a second typeface. Fraunces is the only family. If a role seems to need a different one, change the role.
- **Don't** introduce a second chromatic accent. Late Edition Navy is the only voice. On Air Green is structurally exempt because it carries pipeline status, not visual weight.
- **Don't** use em dashes (U+2014) in copy. Use commas, colons, parentheses, or two sentences. Also not `--`.
- **Don't** use `#000` or `#fff`. Every neutral is tinted toward the NRK blue hue.
- **Don't** add side-stripe borders (`border-left` greater than 1px as a coloured accent). Per the impeccable absolute bans.
- **Don't** apply faux-vintage filters, sepia, paper-tear textures, or any other newspaper-pastiche. Editorial gravitas, not costume.
