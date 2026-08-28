# Barbershop Website Template

A barbershop website template by **Wilson Innovations** — a single-page marketing site for barber shops,
barber lounges and multi-chair cut studios.

- **Build:** a single self-contained `index.html` (inline CSS + inline JS) — no build tools, no frameworks, runs from `file://`.
- **Status:** ships with a `noindex` robots meta (remove it and the `<!-- DEMO -->` comment when a client site goes live).
- **Fictional placeholder brand:** "Chrome Line Barber Co." serving the Tampa Bay Area, phone (727) 555-0119.
  Swap the business name, phone, service area, barber roster, reviews and photos for the real client before launch.

## Provenance

Converted to a template on **2026-08-28** from a retired Wilson Innovations demo build. All business-identifying
content — real name, real address, real phone, real barber names, real customer reviews, Google review counts and
listing photos — was removed. Everything that remains is either the reusable design system or invented placeholder
copy. No real person, business, licence, founding year or social account is referenced anywhere on the page.

## Sections

- Sticky header with hexagon brand mark and a click-to-call button (icon-only at ≤600px)
- Full-bleed Ken Burns hero with headline, dual CTAs and a four-cell glass trust chip
- Scrolling marquee ticker of services and contact details
- "The chairs" — a named-barber roster, each card carrying a review quote (built for shops where clients request a barber by name)
- Four-card services grid (cuts/fades/line-ups, beard work & shaves, kids' cuts, appointments)
- "The room" feature split — copy on one side, a 4:5 photo on the other, with a pull quote
- Six-frame mixed-span photo gallery (two wide, one tall, three standard)
- Rating hero plus a three-column masonry review wall
- Visit band — hours table with today's row auto-highlighted, contact details, call/text CTAs
- Three-column footer with the Wilson Innovations credit

## Design — "Navy & Chrome" (dark glow system)

- **Palette:** deep navy-black canvas (`#05070c` / `#080c15` / `#0c1220`) + graphite steel panels
  (`#111a29` / `#18233a` / `#22304b`) + a chrome-silver signal (`#c6d4e4` → `#8ba1ba`) applied as a
  metallic `linear-gradient` sweep on buttons, headings and the brand mark.
- **Fonts:** Squada One (condensed display) + Inter (body/UI).
- **Signature motif: the hexagon.** A single `--hexclip` polygon drives the brand mark, eyebrow bullets,
  ticker separators, service icon chips and the barber-roster badges, with a faint hex-grid texture on the
  tinted bands. Cards carry chrome corner brackets and 2–4px radii (precision/machined) rather than soft radii.
- Living background: three drifting cold-steel aurora blobs (simplified under 700px) plus an SVG film grain overlay.
- One-shot scroll reveals (`translateY(26px) scale(.975) blur(7px)`, `.8s cubic-bezier(.2,.7,.2,1)`) via
  IntersectionObserver, with a momentum-scroll safety sweep. All motion is gated behind `prefers-reduced-motion`.
- Reviews use CSS multicol masonry rather than a card grid, so there are no ragged row gaps.
- Mobile header standard: brand never clipped, call CTA flush right, icon-only at ≤600px.
- No fixed/sticky bottom mobile call bar. No contact form — every CTA is a `tel:` or `sms:` link.
- `BarberShop` JSON-LD with `areaServed` and `openingHoursSpecification` only — no street address, no
  `aggregateRating` (add real values only when they can be verified for the client).

## Photos

All imagery is **hotlinked Unsplash stock**, sized through the Unsplash CDN (`?w=…&h=…&q=80&auto=format&fit=crop`).
Nothing is self-hosted, so the template ships with no `assets/` folder. Eight unique photo IDs are used:

| Slot | Unsplash ID |
|---|---|
| Hero background + og:image + Visit split | `photo-1591036723455-84a5624f6763` |
| "The room" feature split | `photo-1576168056582-0a851a87ab8e` |
| Gallery — wide | `photo-1635531955929-91958b3b33ea` |
| Gallery — tall | `photo-1635273051937-a0ddef9573b6` |
| Gallery | `photo-1647140655214-e4a2d914971f` |
| Gallery | `photo-1517832606299-7ae9b720a186` |
| Gallery | `photo-1503951914875-452162b0f3f1` |
| Gallery — wide (bottom) | `photo-1672257493626-038f96997ade` |

Every ID was checked against the global dedup pool (`websites/*/index.html`, `websites/*/README.md`,
`templates/*/index.html`, `templates/*/README.md`) before and after the build — zero collisions. Frames showing a
real shop's signage or a manufacturer's trademark were rejected during selection.

## Customizing for a client

1. Replace the brand name and tagline (header, hero, footer, `ghost` display text, JSON-LD, `og:`/`twitter:` tags).
2. Replace the phone number everywhere — display strings, `tel:` links, `sms:` links, `aria-label`s and JSON-LD.
3. Replace the service area, or add a `PostalAddress` to the JSON-LD and a real address to the Visit band.
4. Replace the two placeholder barbers in "The chairs" with the shop's real roster, or delete the section.
5. Rewrite the four placeholder reviews with the client's real testimonials, and set a real rating in the rating hero.
6. Swap all eight photos for the shop's own room, stations and finished cuts, and update every `alt`.
7. Adjust the hours table, footer hours and JSON-LD `openingHoursSpecification`.
8. Remove the `noindex` robots meta and the `<!-- DEMO -->` comment when going live.

Website by Wilson Innovations — https://wilsoninnovations.net
