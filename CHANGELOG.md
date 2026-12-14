# Changelog

## V0.4.0 — GitHub Pages Migration (`kavvv.absoluteartt.com`)

### Hosting & Domain
- **GitHub Pages Workflow:** Added `.github/workflows/deploy.yml` to build and deploy the static Astro site on every push to `master`.
- **Custom Domain:** Added `public/CNAME` for `kavvv.absoluteartt.com` and updated `astro.config.mjs`, `public/robots.txt`, and `src/pages/index.astro` accordingly.
- **Footer Credit:** Replaced `Lightsail` with `GitHub Pages` and bumped version label to `ver 0.4`.

## V0.3.5 — Mobile Navigation Spacing
- Added mobile `row-gap` in `Navigation.astro` to give clear vertical breathing room between the wrapped `Practice` link and the theme toggle.

## V0.3.4 — Pixel-Accuracy & Theme Update

### Visual & Layout (V0.3 Reference Match)
- **Typography & Scale:** Reduced specific text elements ("Founder · Auteur · Visualist", "2021 — till date", etc.) to an ultra-small `0.65rem` editorial scale (`.text-micro`).
- **Column Constraints:** Narrowed the central reading column to `500px` for a stronger, document-like editorial layout.
- **Top Navigation:** Centered the navigation links over the text column and aligned the new theme toggle strictly to the right boundary.
- **Hero Composition:** Brought back the `KAVVV ⌁` styling, placed the text securely on the top layer (`z-index: 20`), and correctly positioned the massive `kavvv_logo.png` signature across the background, cradling the text and portrait.
- **Cinematic Separator:** Integrated the provided wavy white separator graphic between sections, strictly aligning it with the reading column width.
- **Footer Reconstruction:** Reverted to the precise V0.2 social layout (Email, LinkedIn, Instagram, X) and refined the credit line to include the `KAVVV ⌁` styling.

### Dark Mode & Interaction
- **Minimal Theme Toggle:** Added a completely borderless, text-less `15px` SVG toggle to the top navigation that gently cross-fades/rotates between a sun and moon.
- **FOUC Prevention:** Injected an inline script to instantly catch system preferences or `localStorage` settings before the page renders, completely preventing flashes of white during loading.
- **Deep Variables Integration:** Transitioned all hardcoded hex values to CSS variables, enabling a flawless, buttery `0.3s` cross-fade between the crisp white light mode and the deep charcoal (`#111`) dark mode.
- **Photographic Inversion:** Applied dynamic `invert()` and `brightness(1.5)` filters to the signature background so it remains visible and striking in dark mode.

### Typographic Refinements
- Reduced the font-weight of the main biography text to `Medium` (500) to soften its "blackness" and presence against both backgrounds.
