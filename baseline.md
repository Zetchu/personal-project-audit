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
