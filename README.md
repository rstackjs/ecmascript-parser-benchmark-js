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
| **SWC Next** | **27.22 ms** | **±0.61%** | **27.09 ms** | **24.35 ms** | **52.85 ms** | **36.74 ops/s** | **baseline** |
| Oxc (raw transfer) | 38.70 ms | ±2.62% | 37.10 ms | 27.06 ms | 86.74 ms | 25.84 ops/s | 1.42× slower |
| Yuku | 41.07 ms | ±1.25% | 40.90 ms | 34.91 ms | 62.06 ms | 24.35 ops/s | 1.51× slower |
| Babel | 149.77 ms | ±2.79% | 152.24 ms | 131.22 ms | 221.04 ms | 6.68 ops/s | 5.50× slower |
| Acorn | 155.58 ms | ±1.73% | 158.65 ms | 144.42 ms | 225.43 ms | 6.43 ops/s | 5.72× slower |
| Oxc | 228.91 ms | ±2.26% | 238.79 ms | 207.52 ms | 322.05 ms | 4.37 ops/s | 8.41× slower |
| SWC | 484.40 ms | ±1.44% | 490.58 ms | 446.90 ms | 584.12 ms | 2.06 ops/s | 17.80× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

**File size:** 2.95 MB

![Bar chart comparing npm parser speeds for checker.ts](charts/checker.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **11.28 ms** | **±1.14%** | **12.20 ms** | **10.54 ms** | **24.92 ms** | **88.63 ops/s** | **baseline** |
| Yuku | 11.56 ms | ±0.74% | 12.21 ms | 10.08 ms | 25.09 ms | 86.50 ops/s | 1.02× slower |
| Oxc (raw transfer) | 14.50 ms | ±2.69% | 17.03 ms | 13.22 ms | 101.03 ms | 68.99 ops/s | 1.28× slower |
| Babel | 46.59 ms | ±1.29% | 48.08 ms | 41.53 ms | 69.87 ms | 21.47 ops/s | 4.13× slower |
| Oxc | 83.08 ms | ±1.53% | 81.07 ms | 71.49 ms | 121.42 ms | 12.04 ops/s | 7.36× slower |
| SWC | 135.36 ms | ±0.97% | 135.93 ms | 127.90 ms | 180.39 ms | 7.39 ops/s | 12.00× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

**File size:** 2.24 MB

![Bar chart comparing npm parser speeds for lib.dom.d.ts](charts/lib_dom.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **4.31 ms** | **±0.79%** | **4.67 ms** | **3.95 ms** | **11.12 ms** | **231.98 ops/s** | **baseline** |
| Yuku | 4.42 ms | ±1.03% | 4.86 ms | 3.98 ms | 14.63 ms | 226.31 ops/s | 1.03× slower |
| Oxc (raw transfer) | 5.30 ms | ±2.13% | 6.44 ms | 4.58 ms | 37.13 ms | 188.62 ops/s | 1.23× slower |
| Babel | 13.60 ms | ±0.63% | 13.97 ms | 12.57 ms | 21.45 ms | 73.51 ops/s | 3.16× slower |
| Oxc | 32.32 ms | ±1.40% | 33.42 ms | 28.92 ms | 69.06 ms | 30.94 ops/s | 7.50× slower |
| SWC | 54.89 ms | ±0.44% | 55.18 ms | 52.76 ms | 66.98 ms | 18.22 ops/s | 12.73× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

**File size:** 0.07 MB

![Bar chart comparing npm parser speeds for react.js](charts/react.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **0.13 ms** | **±0.16%** | **0.14 ms** | **0.12 ms** | **4.27 ms** | **7694.73 ops/s** | **baseline** |
| Oxc (raw transfer) | 0.15 ms | ±5.37% | 0.33 ms | 0.13 ms | 39.86 ms | 6482.98 ops/s | 1.19× slower |
| Yuku | 0.17 ms | ±0.20% | 0.18 ms | 0.15 ms | 3.66 ms | 5785.93 ops/s | 1.33× slower |
| Babel | 0.62 ms | ±0.32% | 0.67 ms | 0.55 ms | 4.04 ms | 1601.39 ops/s | 4.81× slower |
| Acorn | 0.97 ms | ±0.23% | 1.00 ms | 0.88 ms | 4.32 ms | 1033.64 ops/s | 7.44× slower |
| Oxc | 1.42 ms | ±1.48% | 1.61 ms | 1.30 ms | 11.95 ms | 701.89 ops/s | 10.96× slower |
| SWC | 2.90 ms | ±0.40% | 3.03 ms | 2.62 ms | 10.19 ms | 344.33 ops/s | 22.35× slower |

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
