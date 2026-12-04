# PietroAristonCoachingSite

Static site — one HTML file, one CSS file, inline JS. Deploys to GitHub Pages
(custom domain aristonstraining.com) by merging into `main`.

## Mobile scroll snapping (important, hard-won knowledge)

Mobile (≤640px) uses iOS-safe full-screen section snapping via an inner
scroll container (`.site-scroller`). The document never scrolls on mobile —
this exists to work around iOS Safari's root-scroller snap bugs. **Before
touching mobile layout, snap, viewport units, or the mobile header/footer,
read `docs/ios-scroll-snap.md`** — it documents what breaks on iOS, every
approach that was tried and failed, and the verified recipe.

- If iOS snap misbehaves again, rebuild a bare color-section test page with
  URL knobs and A/B on a real iPhone — the methodology is in
  `docs/ios-scroll-snap.md` (a throwaway `/scroll-snapping-test` page was
  used and removed once the fix shipped).
- The `html.snap` class gates all snapping; removing the class restores
  free-scrolling mobile as a fallback.
- Desktop (≥901px, tall screens) uses root-scroller snap via `html.snap` —
  works fine there; leave it alone.
- Scroll-dependent JS must use the `mobileScroll()` helper in index.html,
  never `window.scrollY` directly.
- CSS cache-busting: bump the `style.css?v=` query in index.html whenever
  styles change, or phones keep the stale stylesheet.
- Deployment: changes go live by merging into `main` (GitHub Pages).
