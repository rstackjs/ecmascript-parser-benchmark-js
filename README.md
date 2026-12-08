# ECMAScript Parser Benchmark (npm)

This repository is a fork of [yuku-toolchain/ecmascript-parser-benchmark-js](https://github.com/yuku-toolchain/ecmascript-parser-benchmark-js), maintained to update parser benchmark data and add parsers.

Benchmarks for ECMAScript parsers available as npm packages, including pure JavaScript parsers and native parsers (Zig, Rust).

## System

| Property | Value |
|----------|-------|
| OS | macOS 25.6.0 (arm64) |
| CPU | Apple M5 Max |
| Cores | 18 |
| Memory | 64 GB |
| Runtime | Node.js v24.20.0 |

## Parsers

### [Acorn](https://github.com/acornjs/acorn)

A tiny, fast JavaScript parser, written completely in JavaScript.

### [Babel](https://github.com/babel/babel/tree/main/packages/babel-parser)

A JavaScript compiler and parser used by the Babel toolchain.

### [Oxc](https://github.com/oxc-project/oxc)

A high-performance JavaScript and TypeScript parser written in Rust.

### [Oxc (raw transfer)](https://github.com/oxc-project/oxc)

The native Oxc parser with experimental raw AST transfer enabled.

### [SWC](https://github.com/swc-project/swc)

An extensible Rust-based platform for compiling and bundling JavaScript and TypeScript.

### [SWC Next](https://github.com/swc-project/swc-next)

The next-generation SWC JavaScript and TypeScript parser.

### [Yuku](https://github.com/yuku-toolchain/yuku)

A high-performance & spec-compliant JavaScript/TypeScript compiler written in Zig.

## Benchmarks

### [typescript.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/typescript.js)

**File size:** 7.83 MB

![Bar chart comparing npm parser speeds for typescript.js](charts/typescript.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **29.08 ms** | **±2.41%** | **30.81 ms** | **26.77 ms** | **72.68 ms** | **34.39 ops/s** | **baseline** |
| Yuku | 41.84 ms | ±2.45% | 45.99 ms | 35.92 ms | 75.68 ms | 23.90 ops/s | 1.44× slower |
| Oxc (raw transfer) | 42.00 ms | ±3.12% | 43.26 ms | 27.83 ms | 90.99 ms | 23.81 ops/s | 1.44× slower |
| Babel | 152.22 ms | ±2.59% | 156.04 ms | 137.04 ms | 226.98 ms | 6.57 ops/s | 5.23× slower |
| Acorn | 164.94 ms | ±2.62% | 170.82 ms | 149.51 ms | 253.00 ms | 6.06 ops/s | 5.67× slower |
| Oxc | 236.40 ms | ±2.20% | 243.53 ms | 214.47 ms | 343.91 ms | 4.23 ops/s | 8.13× slower |
| SWC | 482.94 ms | ±1.13% | 489.28 ms | 456.20 ms | 618.18 ms | 2.07 ops/s | 16.61× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

**File size:** 2.95 MB

![Bar chart comparing npm parser speeds for checker.ts](charts/checker.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **Yuku** | **11.91 ms** | **±1.06%** | **12.79 ms** | **10.31 ms** | **34.13 ms** | **83.98 ops/s** | **baseline** |
| SWC Next | 12.12 ms | ±1.70% | 13.59 ms | 10.87 ms | 42.20 ms | 82.48 ops/s | 1.02× slower |
| Oxc (raw transfer) | 14.93 ms | ±2.99% | 17.96 ms | 13.69 ms | 58.05 ms | 67.00 ops/s | 1.25× slower |
| Babel | 48.91 ms | ±1.91% | 51.88 ms | 43.37 ms | 103.42 ms | 20.45 ops/s | 4.11× slower |
| Oxc | 87.20 ms | ±1.65% | 85.21 ms | 75.13 ms | 113.05 ms | 11.47 ops/s | 7.32× slower |
| SWC | 139.14 ms | ±2.76% | 147.28 ms | 133.30 ms | 195.03 ms | 7.19 ops/s | 11.69× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

**File size:** 2.24 MB

![Bar chart comparing npm parser speeds for lib.dom.d.ts](charts/lib_dom.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **Yuku** | **4.45 ms** | **±1.19%** | **5.17 ms** | **4.16 ms** | **13.99 ms** | **224.52 ops/s** | **baseline** |
| SWC Next | 4.51 ms | ±0.31% | 4.67 ms | 4.35 ms | 11.53 ms | 221.64 ops/s | 1.01× slower |
| Oxc (raw transfer) | 5.39 ms | ±1.75% | 6.07 ms | 4.83 ms | 31.76 ms | 185.49 ops/s | 1.21× slower |
| Babel | 19.32 ms | ±1.32% | 20.38 ms | 16.28 ms | 44.95 ms | 51.75 ops/s | 4.34× slower |
| Oxc | 31.12 ms | ±1.08% | 33.01 ms | 29.62 ms | 56.02 ms | 32.13 ops/s | 6.99× slower |
| SWC | 55.42 ms | ±0.42% | 55.86 ms | 53.92 ms | 94.57 ms | 18.04 ops/s | 12.44× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

**File size:** 0.07 MB

![Bar chart comparing npm parser speeds for react.js](charts/react.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **0.14 ms** | **±0.13%** | **0.14 ms** | **0.13 ms** | **1.71 ms** | **7145.00 ops/s** | **baseline** |
| Oxc (raw transfer) | 0.15 ms | ±5.39% | 0.33 ms | 0.13 ms | 28.81 ms | 6578.95 ops/s | 1.09× slower |
| Yuku | 0.17 ms | ±0.11% | 0.17 ms | 0.15 ms | 2.89 ms | 5927.40 ops/s | 1.21× slower |
| Babel | 0.63 ms | ±0.22% | 0.65 ms | 0.59 ms | 9.29 ms | 1599.36 ops/s | 4.47× slower |
| Acorn | 0.95 ms | ±0.36% | 1.01 ms | 0.91 ms | 5.86 ms | 1047.39 ops/s | 6.82× slower |
| Oxc | 1.40 ms | ±1.43% | 1.59 ms | 1.34 ms | 13.85 ms | 715.48 ops/s | 9.99× slower |
| SWC | 2.76 ms | ±0.21% | 2.80 ms | 2.67 ms | 5.38 ms | 361.68 ops/s | 19.76× slower |

## Run Benchmarks

### Prerequisites

- [Node.js 22.18 or later](https://nodejs.org/) - Benchmark runtime
- [pnpm](https://pnpm.io/) - Package manager

### Steps

1. Clone the repository:

```bash
git clone https://github.com/rstackjs/ecmascript-parser-benchmark-js.git
cd ecmascript-parser-benchmark-js
```

2. Install dependencies:

```bash
pnpm install
```

3. Download the benchmark files:

```bash
pnpm run load-files
```

4. Run benchmarks:

```bash
pnpm bench
```

This will run benchmarks on all test files. Results are saved to the `result/` directory.

Benchmark duration is configurable via the environment variables `BENCH_TIME` (timed duration per run in ms, default 10000), `BENCH_WARMUP` (warmup duration in ms, default 2000), and `BENCH_RUNS` (independent runs per parser, default 3). For the most stable numbers, run on AC power with no other applications running.

## Methodology

Each parser is benchmarked using [Tinybench](https://github.com/tinylibs/tinybench) with warmup iterations followed by multiple timed runs. Each run measures the time to parse the source text into an AST. Source files are read from disk once and kept in memory for all iterations.

To keep results stable and fair, every parser × file combination runs in its own freshly spawned process, so JIT state and GC pressure from one parser never affect another. Each combination is benchmarked in multiple independent runs (3 by default), and the reported median is the median across those runs, a statistic that is robust to GC pauses, OS scheduling blips, and other outliers. The RME column shows the relative margin of error (99% confidence) within a run. Differences between parsers smaller than their combined margins should be treated as noise.

Native parsers (Oxc, SWC, SWC Next, Yuku) run through their respective bindings, so measured time includes the binding overhead. Pure JS parsers (Acorn, Babel) run directly in the JavaScript runtime.

`lib.dom.d.ts` is a global declaration script with no imports or exports. SWC parses it as a script rather than a module, because its npm binding otherwise rejects the file's `...arguments` parameter names under module strict mode.
