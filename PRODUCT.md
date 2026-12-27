# Product

## Register

brand

## Users

A single primary user: the maintainer (Benno Kress). Visits the page to copy a feed URL or to one-click subscribe in Apple Podcasts when (re-)setting up a podcast app. Occasional secondary traffic from anyone who follows the GitHub link in a podcast feed and ends up on the page. The design does not optimise for them, but their needs (clear disclaimer, working subscribe link) are still met.

The job-to-be-done is small and recurring: get a feed into a podcast player with as little friction as possible, and trust at a glance that the feeds are current.

## Product Purpose

A static landing page for five unofficial video-podcast RSS feeds of NRK's news programmes: Dagsrevyen (main edition), Dagsrevyen 21 (late edition), Dagsnytt 18 (debate), Kveldsnytt (late night) and Nyhetsmorgen (morning). The actual feeds are generated hourly by a GitHub Actions workflow in the same repository and served from `docs/rss/video/` via GitHub Pages. The page also plays the latest episode of each feed in place.

The page is the public face of the project. It is not a product to grow, monetise, or onboard a wider audience to. Success looks like: the maintainer enjoys looking at it, subscribing is one click, and the disclaimer is honest enough that nobody mistakes it for an official NRK property.

## Brand Personality

Editorial, restrained, confident. Voice is the colophon of a weekend newspaper: quiet, precise, slightly Norwegian-flavoured. Emotional goal is that the visitor feels the project is well-cared-for and the act of subscribing is friction-free. No marketing energy, no urgency, no `Join thousands of …`.

Reference vocabulary lives in the right neighbourhood: NYTimes weekend editions, Klim Type Foundry's site, Are.na. Fraunces variable serif throughout, NRK's own `core-blue` palette as the only chromatic commitment, hairline rules and generous whitespace doing the structural work.

## Anti-references

- **SaaS-Dashboard / Vercel-Template-Look.** Pill buttons with drop-shadows, identical icon-heading-text card grids, hero-with-CTA-and-gradient, system-font defaults. The page is not a product launch.
- **AI-Slop Landing.** Cyan/purple gradients, glow effects, gradient text headlines, glassmorphism, "AI made this" first impression.
- **Tech-Bro Personal Site.** Mono-font everywhere, neon-on-dark, ASCII art, "Engineer / Builder / Founder" persona signalling.

The newspaper idiom itself is welcome, but only when treated seriously. No faux-vintage filters, sepia textures, paper-tear decorations, or other newspaper-pastiche. Editorial gravitas, not costume.

## Design Principles

1. **Brand truth over generic appeal.** Borrow NRK's actual tokens and Norwegian copy fragments where the content carries them. Never substitute anglophone or AI-template defaults.
2. **Whitespace and typography do the heavy lifting.** Colour is an accent, not a structure. Hierarchy through scale, weight, and rule lines. No card containers around elements that don't need a container.
3. **Honest disclaimer, designed in.** The unofficial / personal-use status sits in the colophon as part of the design, not as fine print added afterward.
4. **One reader, one page.** Optimise for what looks right to the maintainer on his own monitor. Don't reverse-engineer for an imagined visitor, SEO, or conversion funnel.
5. **Calm interactions.** No pop-overs, no scroll-triggered animation, no nudges. Subscribe and Copy are quiet text affordances. The page is not trying to convert anyone.

## Accessibility & Inclusion

Pragmatic best-effort. WCAG AA as a loose target, no formal audit.

Already in place: `:focus-visible` outline on every action, `prefers-reduced-motion` honoured, `prefers-color-scheme` dark mode mirrors light, semantic landmarks (`main`, `header`, `footer`, `article`), `aria-hidden` on purely decorative glyphs.

Out of scope: WCAG AAA contrast, formal screen-reader scripting, multi-language tagging beyond `lang="en"`.
