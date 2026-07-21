# Engineering Implementation Guide: Index.hr

## Reproducing the Baseline

To accurately reproduce these bottlenecks and validate your fixes, you must configure your DevTools environment to match the true "cold start" mobile user experience.

1. **Device Emulation:** Moto G4
2. **Network Throttling:** Standard 4G (150ms RTT, 1.6 Mbps Down)
3. **CPU Throttling:** 4x Slowdown
4. **Context:** **Strict Incognito Mode.** (Do not profile in standard tabs. IndexedDB cache drift and pre-compiled V8 JIT scripts will skew your evaluation metrics).

---

## Required Fixes

### 1. Defer Teads.tv and Third-Party Ad Initialization

- **The Mechanism:** The `s8t.teads.tv/sdk` script evaluates synchronously on the main thread, monopolizing it for 18.2 seconds during the critical loading window.
- **The Fix:** Move the initialization of programmatic ad slots out of the critical path. Wrap the injection logic in an `IntersectionObserver` so it only fires when the ad slot container is approaching the active viewport.
- **Effort:** Low/Medium. Handled primarily via Tag Manager trigger adjustments or localized script deferrals.
- **Validation:** Time to Interactive (TTI) should drop dramatically. Verify via the DevTools Performance panel that the 18-second long task is eliminated during the initial bootup.

### 2. Implement Code Splitting for Core Bundles

- **The Mechanism:** `mobile-bundle.min.js` (627 KB) and `mobile-bundle.min.css` (612 KB) are monolithic. Chrome Coverage profiles show that 84% of the CSS and 71% of the JS are unused during initial load.
- **The Fix:** Configure the bundler to implement component-level and route-level code splitting. Extract critical above-the-fold CSS to inline in the `<head>`, and lazy-load the remaining stylesheets and JavaScript chunks.
- **Effort:** High. Structural refactor of the CI/CD compilation pipeline.
- **Validation:** The Network waterfall should show multiple smaller JS/CSS chunks. Chrome Coverage should report < 20% unused bytes on the homepage.

### 3. Resolve Scroll Jank and Layout Thrashing

- **The Mechanism:** While scrolling, dynamic ad insertion triggers synchronous `Layout` recalculations. Elements are artificially using `transform: translate3d(0,0,0)`, creating over 280 forced paint layers that exhaust GPU memory.
- **The Fix:**
  - Remove `translate3d(0,0,0)` and unnecessary `will-change: transform` tags from static article cards.
  - Debounce DOM read/write operations during scroll events using `requestAnimationFrame`.
- **Effort:** Low. CSS cleanup and scroll-handler debouncing.
- **Validation:** The Performance Flame Chart should show a consistent 60fps during scroll, with no red "Layout Thrashing" flags indicating forced synchronous layouts.

### 4. Enable Production Source Maps

- **The Mechanism:** `mobile-bundle.min.js` throws exceptions in production (e.g., `googletag.pubads is not a function`), but the missing `.map` files make stack traces unreadable.
- **The Fix:** Enable source map generation in the production build step and upload them directly to the error monitoring service during deployment. Do not expose them to the public network.
- **Effort:** Low. Build config toggle.
- **Validation:** Unminified code traces will successfully populate in the team's crash monitoring dashboard.

---

## Domains Evaluated but Out of Scope

- **Offline Support / PWA:** Not prioritized. As a real-time news platform, offline caching beyond basic service worker asset caching provides minimal value to the core business model.
- **Protocol Upgrades:** The server already successfully negotiates over HTTP/2, meaning connection multiplexing is functioning correctly without intervention.
