# Bayut Investors Hub — Explore Investment Zones prototype

Single-file interactive prototype (`index.html`) of the Investors Hub mobile app with the new
**Explore Investment Zones** feature, built against the Figma design system of
`Investor - Bayut.sa` (file `etOSct0HSguwJpNK4bOGMa`, section `10009:21821` "Mobile Responsive Design").

## Open it

Double-click `index.html`, or run a local server (needed so the Unsplash images load over http):

```bash
node tools/dev-server.js   # serves on http://localhost:4173
```

## Screens & behaviour

- **Home** (non-scrolling): colored `#121923` header with the real logo SVG + language switch.
  Quick Access = **ROI Calculator** (opens a working calculator sheet), **Top Picks**, and a
  full-width **Explore Zones** card (NEW). Uses the exact Figma icons for ROI / Top Picks, and the
  bottom-nav map icon for Explore Zones. Below: the "Talk to Advisor" guidance card.
- **Bottom nav**: Home · Explore (small red dot) · Projects · Services · More.
  Projects & Services are intentionally **non-tappable**. My Portfolio lives inside **More**.
- **Explore**: label "New", heading "Explore Zones", chips
  (All zones / Ready to Invest / Coming Soon / Riyadh / Jeddah / Red Sea & Giga Projects / Economic Zones).
  Zones render as an **Instagram-reels 2-column grid** (hero feature card + grid) with a floating
  **Map/List** toggle.
- **Map** (Airbnb dark): each free zone drawn as a **boundary outline** with a center icon + label,
  color-coded (green = ready, amber = coming soon). Tap a zone → compact card (status · name ·
  projects · price · View zone). Same chips as the list; pan / zoom / reset.
- **Zone detail**: full-bleed hero image + name + status dot, About, Location
  (region / nearest international airport / nearby landmarks), mini map, Timeline, Projects in the
  zone, Explore projects in other zones, sticky **Raise a Query** CTA.
- **More**: profile banner + Reports / Investment Tools tiles + menu (My Portfolio "moved here",
  Explore Zones NEW, Our Services, Profile Settings, Language, Currency, Area, Go to bayut.sa, Logout).
- **Zone types**: Ready to Invest (green dot) vs Coming Soon (amber dot) everywhere.
- Full **English / Arabic (RTL)** toggle via the globe.

## Imagery

Real photos from Unsplash CDN (`images.unsplash.com/photo-…`), each verified to return 200 and be
on-topic (Riyadh skyline, Red Sea coast, container port, Gulf coast, futuristic architecture, Saudi
heritage). Requires a network connection. The stylized Saudi map under the map/detail views is
generated SVG (not a placeholder photo).

## Tokens (from Figma via MCP)

Font **Plus Jakarta Sans** (+ IBM Plex Sans Arabic for RTL) · bg `#0E1116` · card `#121923` ·
borders `#1E2835` / `#2A3747` · primary `#28B16D` · primary-10 `#208E57` · danger `#CE2929` ·
greys `#F9FAFB → #1F2937` · CTA gradient `#28B16D → #006169`.
