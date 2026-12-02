# Performance and layout stability budget

Core Web Vitals "good" thresholds (Google web.dev; measured at the 75th percentile of real visits):
- LCP (loading) <= 2.5 s
- INP (responsiveness) <= 200 ms
- CLS (visual stability) <= 0.1
Poor starts at LCP > 4 s, INP > 500 ms, CLS > 0.25. The same thresholds apply to mobile and desktop.
Note: Lighthouse is a lab tool and does not measure INP; it uses TBT as a stand-in. Field data (CrUX/PageSpeed Insights) shows the real numbers.

## Spec these for every screen
1. Name the LCP element (usually hero image or main heading). Do not lazy-load it; give it a size.
2. Reserve space for anything that arrives late: images/video with `width` and `height` (or `aspect-ratio`), ads/embeds with fixed min-height, skeletons that match final size, web fonts with a fallback of similar metrics.
3. Do not insert content above existing content after load (banners, cookie bars) unless it overlays or space was reserved.
4. Interactions must respond within 200 ms: keep tap handlers light, defer heavy work, show pressed state immediately.
5. Images: modern formats, correct `sizes`/`srcset`, lazy-load below the fold.
6. Ship less JavaScript on mobile; load non-critical code after first interaction or when visible.
7. Test with CPU and network throttling, not only on a fast laptop.

## Budget table to include in the spec
| Metric | Target | How verified |
|---|---|---|
| LCP | <= 2.5 s | PageSpeed Insights / DevTools |
| INP | <= 200 ms | field data or DevTools |
| CLS | <= 0.1 | DevTools layout shift regions |
