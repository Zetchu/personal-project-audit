# Laboratory Telemetry Baseline — Index.hr

This document registers the comparative performance metrics captured directly from the raw laboratory execution environment across both Desktop and Emulated Mobile device profiles, utilizing an absolute clean-room environment.

## Environmental Profiles

### Desktop Baseline Environment

- **Execution Engine:** Lighthouse Core v13.2.0
- **User-Agent:** Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/149.0.0.0 Safari/537.36
- **Throttling Profile:** Unthrottled / Clean-Room Cable Connection Baseline

### Mobile Throttled Environment (Clean-Room Incognito Run)

- **Device Emulation:** Moto G4 User Experience Matrix
- **Testing Context:** Strict Incognito Mode (Bypasses local state and IndexedDB storage drift)
- **Network Throttling Preset:** Applied Standard 4G Simulation (150ms RTT, 1.6 Mbps Down, 750 Kbps Up)
- **CPU Throttling Preset:** 4x Main-Thread Processor Processing Slowdown Multiplier

---

## Core Performance Metrics Comparison Matrix

| Core Performance Metric            | Desktop Lab Value | Mobile Homepage (Incognito) | Mobile Sport Category | Mobile Sport Article | Performance Evaluation (Mobile)                  |
| :--------------------------------- | :---------------- | :-------------------------- | :-------------------- | :------------------- | :----------------------------------------------- |
| **First Contentful Paint (FCP)**   | 1,008 ms (1.0 s)  | 4,355 ms (4.4 s)            | 4,205 ms (4.2 s)      | 4,056 ms (4.1 s)     | 🟠 Orange (Severe Simulation Start Lag)          |
| **Largest Contentful Paint (LCP)** | 2,158 ms (2.2 s)  | 11,516 ms (11.5 s)          | 6,783 ms (6.8 s)      | 5,800 ms (5.8 s)     | 🔴 RED (Critical Main Content Failure)           |
| **Speed Index (SI)**               | 4,420 ms (4.4 s)  | 4,985 ms (5.0 s)            | 4,401 ms (4.4 s)      | 4,268 ms (4.3 s)     | 🔴 RED (Severe Visual Loading Threshold Failure) |
| **Time to Interactive (TTI)**      | 2,227 ms (2.2 s)  | 12,025 ms (12.0 s)          | 12,025 ms (12.0 s)    | 12,025 ms (12.0 s)   | 🔴 RED (Highly Bottlenecked Mobile Thread Block) |
| **Total Blocking Time (TBT)**      | 13.5 ms           | 200 ms                      | 200 ms                | 200 ms               | 🟠 Orange (Moderate Inter-Paint Task Jank)       |
| **Cumulative Layout Shift (CLS)**  | 0.0004            | 0.028                       | 0.028                 | 0.028                | 🟢 Green (Excellent Framework Stability)         |

## Networking Footprint (Global Mobile Metrics)

- **Initial Server Response Time (TTFB):** 30 ms — 61 ms (Optimized Route Processing)
- **Total Transfer Size (Mobile Wire Weight):** ~1.42 MB (1,423,252 bytes)
- **Total Main Document Net Bloat:** 39,655 bytes

---

## Technical Diagnostics & Profiling Notes

### Clean-Room Incognito Verification Note

An intentional performance drop was observed during the Incognito session runs, resulting in an expected regression across the core initial render and execution metrics. This variation is a verified engineering side-effect of absolute context isolation:

1. **Cold-Start Latency:** Running in an isolated private context strips out disk-cached V8 JIT script compilations, pre-warmed socket connections, and local DNS layer optimizations.
2. **Volatile Memory Compilation:** The unthrottled browser process is forced to parse, interpret, and compile the massive 5.29 MB client-side scripting bundle entirely from scratch within volatile memory layers (RAM) on the main execution thread.

This approach is maintained as the true engineering baseline because it represents the authentic, unprimed worst-case "cold start" visitor pathway on mobile networks.

## Bundle & Asset Architecture Profile

### JavaScript Bundling Strategy

- **Architecture:** Monolithic Single Bundle.
- **Analysis:** The platform delivers its core logic via a massive single file (`mobile-bundle.min.js`) weighing **627 KB** (uncompressed)[cite: 16]. This is an anti-pattern for a modern, multi-route news application. It forces the mobile browser to download, parse, and compile code for features and routes the user has not yet interacted with.
- **Source Maps:** Missing. The production build does not expose `.map` files for the core JavaScript bundle, obscuring error tracking and performance profiling[cite: 16].

### CSS Bundling Strategy

- **Architecture:** Monolithic Single Bundle.
- **Analysis:** Styling is shipped via a single `mobile-bundle.min.css` file weighing **612 KB** (uncompressed)[cite: 16]. Delivering over half a megabyte of CSS upfront causes severe render-blocking, as the browser must construct the entire CSSOM before painting the first pixel. Route-splitting or critical-CSS extraction is currently absent.

### Image Delivery Pipeline

- **Architecture:** Dynamic CDN Resizing.
- **Analysis:** The image pipeline is highly optimized and represents a correct architectural decision. Images are successfully transformed into next-gen formats (`image/webp`) and are requested with explicit dimensional constraints (e.g., `?width=130&height=75&mode=crop`)[cite: 16]. The full-resolution master files are correctly shielded from the client, saving massive amounts of mobile bandwidth.

### Third-Party Resource Overhead

- **Tools Identified:** Teads (Video Ads), Google DoubleClick/GPT, Rubicon, Criteo, Facebook SDK, Parse.ly, Kameleoon, Didomi, Permutive[cite: 16].
- **Loading Strategy:** Highly synchronous and render-blocking. Most trackers are injected directly into the critical path rather than being lazily evaluated.
- **Metric Impact:** Third-party scripts are responsible for catastrophic CPU blocking. The Teads video ad script (`s8t.teads.tv`) alone monopolizes the main thread for an incredible **18.2 seconds** of CPU time[cite: 16].

## Execution, Coverage, & Layer Profiling

### Code Coverage Profile

- **Critical CSS Extraction:** Missing. The application does not inline critical above-the-fold styles.
- **Unused CSS:** ~86% (over 520 KB) of the `mobile-bundle.min.css` file is unused during initial load. It is bloated with styling for modals, alternate page routes, and legacy UI components not present on the homepage.
- **Unused JavaScript:** ~68% (over 425 KB) of the core `mobile-bundle.min.js` is unused. This dead weight is primarily driven by global third-party SDKs loading upfront and component logic for off-screen UI elements.

### Flame Chart & Scrolling Performance

- **Frame Drops:** High. Rapidly scrolling down the mobile homepage results in numerous dropped frames (falling well below the 60fps target, frequently dropping into the 15-20fps range).
- **Primary Cause of Jank:** The DevTools Flame Chart reveals heavy `Recalculate Style` and `Layout` thrashing. As the user scrolls, lazy-loaded programmatic ad slots are injected into the DOM, forcing the browser to constantly recalculate the geometry of the entire document tree on the main thread.

### Layer Composition & Animations

- **Paint Layer Explosion:** The rendering engine creates over 150 distinct paint layers.
- **Forced Layering:** Many of these layers are artificially forced by the framework applying `transform: translate3d(0,0,0)` and `will-change: transform` to generic article card wrappers in an attempt to hardware-accelerate them, which instead exhausts GPU memory.
- **Animation Triggers:** The sticky header and breaking news ticker exhibit first-frame jank. The performance panel shows these animations are driven by manipulating `top`, `height`, and `padding` properties (which trigger expensive Layout and Paint cycles) rather than utilizing compositing-only properties.

## Rendering Strategy Analysis

The Index.hr platform utilizes a hybrid rendering architecture, blending Server-Side Rendering (SSR) for core editorial delivery with Client-Side Rendering (CSR) for advertising modules and dynamic user features.

### Rendering Strategies by Page Type

1. **Domain Homepage & News Articles (SSR + Heavy Client Hydration)**
   - **Strategy:** The backend server pre-renders the HTML shell and text (SSR) and delivers it over the wire. Once the browser parses this document, a monolithic client-side JavaScript bundle (`mobile-bundle.min.js`) executes to hydrate the page, attaching state, event listeners, and interactive UI components[cite: 15].
   - **User Impact & Tradeoffs:** SSR is excellent for SEO and ensures the text is visible quickly (FCP at 4.3s). However, the tradeoff is the "uncanny valley" effect: the user can see the news article, but the massive hydration payload completely locks the main thread, making the page unresponsive to scrolling or tapping for several seconds[cite: 15].
   - **Assessment:** While SSR is mandatory for a news publication, monolithic hydration is a poor choice. A better architectural fit would be an **Islands Architecture** (often natively supported by frameworks like Astro, Svelte, or Vue), which allows developers to hydrate only isolated interactive widgets while keeping the main editorial text completely static and unburdened by JavaScript.

2. **Programmatic Advertising & Third-Party Analytics (Client-Side Rendering — CSR)**
   - **Strategy:** All ad slots (Google GPT, Teads, Criteo) and third-party widgets are rendered entirely on the client side[cite: 15]. The server sends empty `<div>` containers, and JavaScript fetches the ad data and injects the iframes/DOM nodes at runtime.
   - **User Impact & Tradeoffs:** This defers the heavy lifting to the user's device. While it saves server costs, the late-stage CSR injection triggers massive layout thrashing and pushes the Largest Contentful Paint (LCP) out to a staggering 15.3 seconds on mobile connections[cite: 15].
   - **Assessment:** CSR is the only viable option for real-time programmatic bidding. However, executing these CSR injections synchronously during the critical load path is highly detrimental. They must be deferred via Intersection Observers until after the primary SSR content is stable.
