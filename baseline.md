# Performance Audit: Laboratory Telemetry Baseline — Index.hr

This document registers the strict, unedited performance metrics captured directly from the raw laboratory execution environment.

## Environmental Capture Meta Profile

- **Lighthouse Testing Core Version:** 13.2.0
- **Execution Timestamp:** 2026-07-03T19:44:44.357Z
- **Network Request Client User-Agent:** Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/149.0.0.0 Safari/537.36
- **Host Operating Benchmark Matrix Index:** 2938

---

## Core Metrics Capture Data Table

| Core Performance Audit Metric Anchors | Laboratory Measurement Value | Performance Evaluation Mapping Status             |
| :------------------------------------ | :--------------------------- | :------------------------------------------------ |
| **First Contentful Paint (FCP)**      | 1,008 ms (1.0 s)             | Green (Optimized Painting Startup Path)           |
| **Largest Contentful Paint (LCP)**    | 2,158 ms (2.2 s)             | Orange (Moderate Main Element Delay)              |
| **Speed Index (SI)**                  | 4,420 ms (4.4 s)             | 🔴 RED (Critical Loading Threshold Failure)       |
| **Time to Interactive (TTI)**         | 2,227 ms (2.2 s)             | Green (Stable and Responsive Main Thread Startup) |
| **Total Blocking Time (TBT)**         | 13.5 ms                      | Green (Excellent Inter-Paint Long Task Control)   |
| **Cumulative Layout Shift (CLS)**     | 0.0004                       | Green (High Visual Framework Stability)           |

---

## Infrastructure Foundations Assessment

- **Secure Pathway Integration (HTTPS):** Passed (All domain connections are forced through secure, verified SSL pathways).
- **Initial Server Response Time (TTFB):** 55 ms (Outstanding origin host server infrastructure routing capabilities).

## Networking Statistics (Primary Page)

This section maps out the synthetic network telemetry footprint of Index.hr captured during initial page assembly.

### 1. Request, Volume & Resource Overhead Breakdown

- **Total Network Request Count:** 246 requests executed over the wire.
- **Total Data Transferred (Wire Weight):** 3,365,655 bytes (~3.37 MB total wire footprint).
- **Total Resource Footprint (Uncompressed DOM Bloat):** 11,570,080 bytes (~11.57 MB expanded footprint).
- **Compression Reduction Yield:** ~70.9% overall reduction ratio from native document footprints due to layout compression.

### 2. Cache Effectiveness & Soft Refresh Metrics

- **Soft Refresh Transferred Volume:** 4,142 bytes (~4.14 KB total wire exchange).
- **Data Volume Shielded by Cache Elements:** 11,565,938 bytes (~11.57 MB kept internal to layout cache instances).
- **Reduction Yield Due to Local Caching Rules:** 99.96% operational traffic savings pattern achieved upon cache state initialization.

### 3. Payload Allocation Mapped by Asset Classes

- **Scripting Runtime Footprint (JavaScript):**
  - _Total Resource Class Footprint:_ 5,285,420 bytes (~5.29 MB total runtime evaluation weight across 140 operational script targets).
  - _Compressed Target Transferred Footprint:_ 1,572,216 bytes (~1.57 MB).
- **Visual Style Rules Footprint (CSS):**
  - _Total Resource Class Footprint:_ 226,381 bytes (~226 KB across 6 stylesheet nodes).
  - _Compressed Target Transferred Footprint:_ 34,705 bytes (~35 KB).
- **Graphic Media Assets Footprint (Images):**
  - _Total Resource Class Footprint:_ 5,348,014 bytes (~5.35 MB across 78 individual graphical files).
  - _Compressed Target Transferred Footprint:_ 1,605,744 bytes (~1.61 MB).
- **Compression Status Overview:** Both core application-layer JS packages and style matrices utilize layout-level compression rules (GZIP/Brotli). However, multiple raw image targets are loaded inside nested page nodes missing optimized modern delivery configurations (such as AVIF/WebP targets).
