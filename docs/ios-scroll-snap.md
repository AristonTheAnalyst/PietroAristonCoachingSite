# iOS Safari scroll snapping — implementation playbook

How to build full-screen section snapping that actually works on an iPhone.
Everything here was verified on a real device (Dec 2026); the broken
approaches are listed so nobody re-learns them.

## The working recipe (verified)

The document never scrolls on mobile. An inner `<div>` is the scroll root,
and snapping lives on it:

```css
@media (max-width: 640px) {
  html,
  body {
    height: 100%;
    overflow: hidden; /* the document cannot scroll → iOS never retracts its chrome */
  }

  .site-scroller {
    height: 100vh;      /* fallback for Safari < 15.4 */
    height: 100dvh;
    overflow-y: auto;
    scroll-snap-type: y mandatory; /* or proximity if you keep content below the last section */
  }

  main > .section {
    min-height: 100vh;
    min-height: 100dvh;
    scroll-snap-align: start;
  }
}
```

```html
<body>
  <div class="site-scroller">
    <header>…</header>
    <main>
      <section>…</section> <!-- each exactly one viewport tall -->
    </main>
    <footer>…</footer>
  </div>
</body>
```

An in-flow header gets `scroll-snap-align: start` too, so scroll position 0
(header + first section) is its own stable snap point. Keep the header
`position: relative` rather than `static`: it still scrolls in flow, but it
creates a stacking context so the mobile menu panel paints above main.

## Why root-scroller snap fails on iOS

Snapping on `html`/the document scroller looks right in a simulator and
breaks on a real iPhone in three distinct ways:

1. **`dvh` reflow — "lands off-center, then snaps abruptly".** `dvh` tracks
   the visible viewport, and Safari retracts the URL bar on the first swipe
   down (and re-expands it scrolling back up near the top). Every section
   resizes mid-gesture, all snap positions move, and the release position is
   wrong by exactly the bar height. Sections 3+ feel fine because the bars
   have settled by then.
2. **Stale snap index — "scrolling up past the first section snaps to
   section two".** WebKit only updates its internal snap-point index when a
   drag *stops*; chrome transitions during the first swipes leave it stale
   by one, so the correction lands on the wrong section
   ([bug 245722](https://www2.webkit.org/show_bug.cgi?id=245722)).
3. **Fragment links snap back** after an anchor jump
   ([bug 272079](https://www2.webkit.org/show_bug.cgi?id=272079)); programmatic
   scrolls don't re-snap at all
   ([bug 293227](https://wiki.webkit.org/show_bug.cgi?format=multiple&id=293227)).

## Why the inner scroller works

iOS **only retracts the browser chrome when the document scrolls**. An inner
`overflow-y: auto` container scrolls with the chrome permanently in place, so:

- the viewport never changes mid-swipe → no reflow, `dvh` is constant;
- the chrome-driven snap-index bug has no chrome transitions to trigger on.

This is the entire fix. It is also the entire cost — see trade-offs.

## What does NOT work (tested on device, in order)

- `scroll-snap-type` on `html` + `100dvh` sections — worst: reflow + index bug.
- `100lvh` (stable unit) — fixes the reflow only; "slightly better, still
  broken" because the index bug remains.
- `100svh` — "badly broken": when the bars collapse the viewport becomes
  taller than the sections, the next section peeks, and snap geometry can
  never match the visible screen.
- JS snap takeover (scroll listener + manual `scrollTo` correction) — janky,
  fights the user, high maintenance.
- `proximity` vs `mandatory` — irrelevant to the index bug; either works
  once the inner scroller exists.
- `-webkit-overflow-scrolling: touch` — obsolete since iOS 13; ignore it.

## Trade-offs of the inner scroller (accept deliberately)

- **Safari's URL bar never hides** while scrolling → ~100px of vertical
  space lost, permanently, on every page.
- **Mandatory snap traps content below the last snap point.** Anything after
  the last snap target is unreachable (it yanks back). So with `mandatory`:
  hide the footer on mobile, or give it `scroll-snap-align: start` if it
  fits one viewport, or use `proximity`. This repo instead reserves the
  footer's height inside the last section: the section is
  `100dvh - --footer-h` tall and the footer is exactly `--footer-h`, so the
  two fill one viewport and nothing sits below the final snap point. The
  footer height must stay fixed and the section's content must fit the
  reduced height, or the section grows and the trap returns.
- **`window.scrollY` is always 0** — every scroll hook (progress bars,
  back-to-top buttons, reveal-on-scroll) must read the scroller element
  instead. Attach scroll listeners to both `window` and the scroller, and
  pick whichever is active at call time.
- **`#top` anchors**: the `<body>` sits outside the scroller, so fragment
  navigation can't scroll the scroller to the top. Intercept
  `a[href="#top"]` clicks and call `scroller.scrollTo(0)`.
- **Anchors to in-scroller targets still work natively** (the browser
  scrolls the inner container). Keep snap briefly paused during anchor
  jumps and while form fields are focused (a `no-snap` class toggled in JS)
  as defense in depth.
- **Fixed-position elements keep working** as long as no ancestor of the
  scroller has a `transform`/`filter` (a transform on the scroller would
  break `position: fixed` inside it).
- **IntersectionObserver reveal animations keep working** — intersection is
  computed against the viewport and clipped by the scroller automatically.
- **Zoom breaks the snap alignment on iOS.** Safari re-anchors the scroller
  to the tapped point when double-tap zooming, leaving it resting between
  snap points, and WebKit won't re-snap without a drag. Disable double-tap
  zoom with `touch-action: manipulation` (pinch zoom stays — Apple ignores
  `user-scalable=no` for accessibility) and add a `visualViewport` resize
  heal that nudges the scroller back to the nearest snap point.
- **Disable snap for very short viewports** (landscape phones, ≤480px tall):
  content exceeds one viewport and mandatory would trap it. Also disable
  under `prefers-reduced-motion`.

## Debugging methodology

Never debug snap on the real page. Build a bare test page first:

- N full-viewport sections, each a solid distinct color, **no header, no
  footer, no images, no carousels, no text** — the colors tell you exactly
  where the scroll lands.
- URL params as A/B knobs, e.g. `?snap=mandatory|proximity|none`,
  `?unit=vh|lvh|dvh`, `?scroller=inner` (the working architecture),
  `?header` (fake 88px static header). One variable per run; compare on the
  actual device.
- This project used a throwaway copy at `/scroll-snapping-test` during
  debugging and removed it once the fix shipped; rebuild one the same way
  whenever snap misbehaves on device.

## Support data

- `dvh`/`lvh`/`svh`: Safari & iOS Safari **15.4+**
  ([caniuse](https://caniuse.com/viewport-unit-variants),
  [release notes](https://developer.apple.com/documentation/safari-release-notes/safari-15_4-release-notes)).
  `100vh` fallback is the pre-15.4 behavior.
- `scroll-snap-type` on the root: supported since iOS 11, buggy as described.
- `scroll-snap-stop`: iOS 15.2+ — don't rely on it.
- Key WebKit bugs: [245722](https://www2.webkit.org/show_bug.cgi?id=245722),
  [272079](https://www2.webkit.org/show_bug.cgi?id=272079),
  [293227](https://wiki.webkit.org/show_bug.cgi?format=multiple&id=293227).

## This repo's implementation

- `index.html` — `.site-scroller` wraps header/main/footer; `mobileScroll()`
  helper picks the active scroller; `#top` clicks intercepted; snap paused
  during anchor jumps and form focus (`no-snap` class).
- **Keyboard + apply form (mobile) — superseded, kept as reference:** the
  apply form was replaced by a full-bleed photo section; the booking CTA
  (Calendly) lives in the pricing section, and the intake questions live
  in Calendly's invitee form, so the keyboard handling code was removed
  with the form. If a form ever returns, re-apply this recipe:
  the last section has no scroll slack below it, so WebKit can't scroll the
  scroller to lift a focused field above the keyboard — and iOS ignores
  `overflow:hidden` on html/body for keyboard avoidance, so it scrolls the
  *document* instead, and after dismissal the page can stay offset with a
  gap below the last section until reload. While the form is focused, add
  `.kb-open`, which fixes the body in place (`position: fixed`) so the
  document cannot scroll at all, and pad the scroller's bottom by the
  keyboard height (estimated on focusin, refined once the keyboard settles
  — never per frame, because layout changes during the keyboard animation
  re-trigger WebKit's avoidance scroll and make the page crawl behind it)
  so WebKit scrolls the scroller instead; a debounced one-shot nudge (after
  the keyboard settles) keeps the focused field above the keyboard, and a
  scroll clamp keeps the user from scrolling into the padding — the blank
  "no man's land" — below the last section while the keyboard or select
  picker is up. On blur the class and padding are removed once the keyboard
  has closed, the document is re-pinned (iOS can re-scroll it
  asynchronously during dismissal), the scroller is clamped past any
  over-scroll, and `healSnap` re-snaps. `interactive-widget` viewport meta
  is NOT a fix here — iOS Safari still doesn't support it (WebKit bug
  259770).
- `style.css` — mobile block under `html.snap`: inner scroller, one
  viewport per section (`100vh` → `100dvh`), the footer shares the last
  screen (`--footer-h` reserved out of the last section's min-height; the
  live build ends on pricing, while the development branch ends on the
  apply section and also reserves room for its photo), bottom-overscroll
  reveal painted ink to match the footer at the end of the page, snap off
  for ≤480px-tall viewports and `prefers-reduced-motion`. The mobile
  header stays in flow but is `position: relative` so its `<details>` menu
  panel stacks above main. The privacy page is a normal scrolling page
  (no `html.snap`), so it keeps the compact mobile footer without any snap
  math and uses the same header/menu. The live build (`main`) ends on
  pricing and omits My Projects. The development branch keeps the My
  Projects carousel: a native horizontal scroll-snap scroller on mobile,
  where the photo and card for each project sit in one grid column, so one
  pair is centred with the neighbours peeking in at the edges. The browser
  owns the gesture, momentum, and snapping; JS only mirrors the active
  column to the dots and runs autoplay. Desktop keeps the original
  photo-left / three-card grid.
  The hero is deliberately **not** a snap target: the header's snap point
  at scroll 0 is the home view (header + hero together), so a swipe up from
  section 2 lands on it instead of a header-less hero.
  Desktop (≥901px, root-scroller snap) is untouched.
