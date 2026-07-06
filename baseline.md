# Laboratory Telemetry Baseline — Index.hr

This document registers the strict performance metrics captured directly from the raw laboratory execution environment using Lighthouse Core v13.2.0.

## Environmental Profile

- **Execution Timestamp:** 2026-07-03T19:44:44.357Z
- **User-Agent:** Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/149.0.0.0 Safari/537.36
- **Host Benchmark Index:** 2938

## Core Performance Metrics

| Core Performance Metric            | Laboratory Value | Status                                               |
| :--------------------------------- | :--------------- | :--------------------------------------------------- |
| **First Contentful Paint (FCP)**   | 1,008 ms (1.0 s) | 🟢 Green (Optimized Painting Startup Path)           |
| **Largest Contentful Paint (LCP)** | 2,158 ms (2.2 s) | 🟠 Orange (Moderate Main Element Delay)              |
| **Speed Index (SI)**               | 4,420 ms (4.4 s) | 🔴 RED (Critical Loading Threshold Failure)          |
| **Time to Interactive (TTI)**      | 2,227 ms (2.2 s) | 🟢 Green (Stable and Responsive Main Thread Startup) |
| **Total Blocking Time (TBT)**      | 13.5 ms          | 🟢 Green (Excellent Inter-Paint Long Task Control)   |
| **Cumulative Layout Shift (CLS)**  | 0.0004           | 🟢 Green (High Visual Framework Stability)           |

## Networking Footprint

- **Initial Server Response Time (TTFB):** 55 ms
- **Total Network Requests:** 246 requests
- **Total Transfer Size (Wire Weight):** ~3.37 MB (3,365,655 bytes)
- **Total Resource Size (Uncompressed Bloat):** ~11.57 MB (11,570,080 bytes)
- **Soft Refresh Cache Savings Ratio:** 99.96% operational traffic savings
