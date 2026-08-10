# Arrow Asphalt — Demo Website

A single-page demo site built for **Arrow Asphalt**, an owner-run asphalt contractor in St. Petersburg, FL. Part of the Wilson's Websites demo-first pitch workflow (build first, then share the link).

## The business
- **Name:** Arrow Asphalt
- **Location:** 5165 26th Ave N, St. Petersburg, FL 33710 (serves St. Petersburg & Pinellas County / greater Tampa Bay)
- **Phone:** (727) 576-4111
- **Availability:** Open 7 days by appointment; free on-site estimates (GBP lists 7-day 9 AM–5 PM — presented as by-appointment / free-estimate framing)
- **Google:** 5.0 ★ (36 reviews)
- **Owner:** Steve / Steven (on every job)
- **Known for:** sharpest/most-competitive pricing, on-time, does what he says, great communication, HOA & community parking-lot work, repeat clients over 6+ years
- **Services:** sealcoating · asphalt driveways · parking lots & HOA · repairs, patching & crack sealing

## Design (Tier 1 — Clean Slate)
- **Fonts:** Londrina Solid (bold poster/road-sign display) + Noto Sans Mono (technical mono body), via Google Fonts — industrial road-work feel.
- **Palette:** asphalt black, road-stripe yellow, concrete gray.
- **Layout:** sticky header (call CTA flush right, icon-only ≤600px, hamburger mobile nav), full-bleed hero over a sealcoating crew with a slow Ken Burns settle, asphalt trust strip, four service cards, a "why they keep calling Arrow" feature band (owner on every job), a pull quote, three real Google reviews, a free-estimates / service-area block, and an asphalt CTA band.
- Scroll reveals use the finalized recipe (translateY + scale + blur, .8s ease, IntersectionObserver rootMargin bottom +12%), all gated behind `prefers-reduced-motion`.
- No fixed/sticky bottom mobile call bar (the header call CTA is the persistent contact affordance).

## Image credits (Unsplash placeholder stock — swap in real job photos after sale)
All IDs verified HTTP 200 and de-duplicated against every existing site (`websites/*/index.html` + `websites/*/README.md`) and `templates/*/` immediately before download. Every candidate was visually inspected against its alt text before selection.

- `hero.jpg` / `og-preview.jpg` — sealcoating crew spray-applying fresh sealcoat across a road with cones and a worker in high-vis: `photo-1706922942734-55cd441ed755`
- `sealcoat.jpg` — two workers in high-vis hand-applying fresh sealcoat to asphalt: `photo-1555091097-2da872e5fb7c`
- `driveway.jpg` — smooth new asphalt driveway curving through a yard up to a home: `photo-1712239122344-309ed117a144`
- `parkinglot.jpg` — aerial of a large freshly sealcoated and line-striped commercial parking lot: `photo-1721137531741-58a7f8a5a735`
- `repair.jpg` — cracks in an asphalt lot sealed with fresh black crack filler: `photo-1599680167051-0baf912ac840`
- `feature.jpg` — asphalt paving crew running a paver and roller to lay a fresh street: `photo-1693019108329-1889fb170f2e`

## Notes / conventions
- `noindex, nofollow` is set while this is a demo — remove the robots meta (see the `<!-- DEMO -->` comment in `<head>`) when the site goes live.
- Open Graph and Twitter Card tags use absolute URLs at `https://wilsoninnovations.net/arrow-asphalt/` for correct link previews.
- GeneralContractor / LocalBusiness JSON-LD structured data included.
- No contact forms, no fixed bottom call bar. No invented facts (no prices, emails, license numbers, or founding years). Rating shown (5.0 ≥ 4.4). Reviews are real Google reviews, attributed by first name + last initial.
- Confirm the best contact number on the call before going live.

## Deploy
Static single file — `index.html` + `assets/`. Hosted via GitHub Pages at:
**https://wilsoninnovations.net/arrow-asphalt/**

---
Website by [Wilson Innovations](https://wilsoninnovations.net).
