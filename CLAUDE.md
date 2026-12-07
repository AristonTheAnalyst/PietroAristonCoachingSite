# PietroAristonCoachingSite

Static site — one HTML file, one CSS file, inline JS. Deploys to GitHub Pages
(custom domain aristonstraining.com) by merging into `main`.

## Mobile scroll snapping (important, hard-won knowledge)

Mobile (≤640px) uses iOS-safe full-screen section snapping via an inner
scroll container (`.site-scroller`). The document never scrolls on mobile —
this exists to work around iOS Safari's root-scroller snap bugs. Snapping
on the root scroller fails on iOS because `dvh` reflows as the URL bar
retracts and WebKit keeps a stale snap index (bug 245722); an inner
`overflow-y: auto` container never moves the browser chrome, so neither
failure mode can trigger.

- If iOS snap misbehaves, rebuild a bare color-section test page (solid
  color per full-viewport section, no header/footer/images/text) with URL
  knobs for one variable at a time, and A/B it on a real iPhone.
- The `html.snap` class gates all snapping; removing the class restores
  free-scrolling mobile as a fallback.
- Desktop (≥901px, tall screens) uses root-scroller snap via `html.snap` —
  works fine there; leave it alone.
- Scroll-dependent JS must use the `mobileScroll()` helper in index.html,
  never `window.scrollY` directly.
- CSS cache-busting: bump the `style.css?v=` query in index.html whenever
  styles change, or phones keep the stale stylesheet.
- Deployment: changes go live by merging into `main` (GitHub Pages).
