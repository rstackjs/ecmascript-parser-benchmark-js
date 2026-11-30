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
| **SWC Next** | **35.76 ms** | **±3.04%** | **36.80 ms** | **26.61 ms** | **90.09 ms** | **27.96 ops/s** | **baseline** |
| Oxc (raw transfer) | 39.38 ms | ±2.26% | 39.78 ms | 28.12 ms | 87.10 ms | 25.39 ops/s | 1.10× slower |
| Yuku | 40.38 ms | ±0.76% | 39.58 ms | 35.98 ms | 58.43 ms | 24.76 ops/s | 1.13× slower |
| Babel | 149.39 ms | ±2.67% | 158.78 ms | 136.08 ms | 263.36 ms | 6.69 ops/s | 4.18× slower |
| Acorn | 158.96 ms | ±2.02% | 164.44 ms | 146.97 ms | 275.13 ms | 6.29 ops/s | 4.45× slower |
| Oxc | 263.45 ms | ±1.76% | 277.43 ms | 249.93 ms | 397.57 ms | 3.80 ops/s | 7.37× slower |
| SWC | 478.11 ms | ±1.96% | 494.27 ms | 460.77 ms | 659.48 ms | 2.09 ops/s | 13.37× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

**File size:** 2.95 MB

![Bar chart comparing npm parser speeds for checker.ts](charts/checker.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **11.99 ms** | **±0.46%** | **12.39 ms** | **11.33 ms** | **21.98 ms** | **83.40 ops/s** | **baseline** |
| Yuku | 12.41 ms | ±1.42% | 13.92 ms | 10.56 ms | 31.63 ms | 80.56 ops/s | 1.04× slower |
| Oxc (raw transfer) | 14.52 ms | ±2.83% | 17.38 ms | 13.83 ms | 57.81 ms | 68.89 ops/s | 1.21× slower |
| Babel | 48.06 ms | ±0.96% | 49.39 ms | 43.76 ms | 90.62 ms | 20.81 ops/s | 4.01× slower |
| Oxc | 91.45 ms | ±1.50% | 89.02 ms | 79.13 ms | 110.90 ms | 10.94 ops/s | 7.63× slower |
| SWC | 138.19 ms | ±0.64% | 139.12 ms | 134.08 ms | 252.26 ms | 7.24 ops/s | 11.52× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

**File size:** 2.24 MB

![Bar chart comparing npm parser speeds for lib.dom.d.ts](charts/lib_dom.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **Yuku** | **4.37 ms** | **±1.03%** | **4.82 ms** | **4.08 ms** | **69.70 ms** | **229.02 ops/s** | **baseline** |
| SWC Next | 4.50 ms | ±0.27% | 4.64 ms | 4.38 ms | 11.19 ms | 222.21 ops/s | 1.03× slower |
| Oxc (raw transfer) | 5.26 ms | ±2.31% | 6.38 ms | 4.82 ms | 30.92 ms | 189.98 ops/s | 1.21× slower |
| Babel | 18.86 ms | ±0.78% | 19.34 ms | 15.77 ms | 35.69 ms | 53.02 ops/s | 4.32× slower |
| Oxc | 33.65 ms | ±1.07% | 34.82 ms | 31.06 ms | 77.38 ms | 29.72 ops/s | 7.71× slower |
| SWC | 55.49 ms | ±0.27% | 56.42 ms | 54.73 ms | 73.19 ms | 18.02 ops/s | 12.71× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

**File size:** 0.07 MB

![Bar chart comparing npm parser speeds for react.js](charts/react.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **0.14 ms** | **±0.16%** | **0.15 ms** | **0.13 ms** | **6.99 ms** | **7130.12 ops/s** | **baseline** |
| Oxc (raw transfer) | 0.16 ms | ±5.30% | 0.33 ms | 0.13 ms | 32.52 ms | 6300.88 ops/s | 1.13× slower |
| Yuku | 0.17 ms | ±0.08% | 0.17 ms | 0.15 ms | 1.03 ms | 6039.27 ops/s | 1.18× slower |
| Babel | 0.61 ms | ±0.13% | 0.62 ms | 0.58 ms | 2.50 ms | 1629.77 ops/s | 4.37× slower |
| Acorn | 0.94 ms | ±0.17% | 0.95 ms | 0.89 ms | 2.55 ms | 1068.09 ops/s | 6.68× slower |
| Oxc | 1.49 ms | ±1.29% | 1.63 ms | 1.43 ms | 14.86 ms | 671.44 ops/s | 10.62× slower |
| SWC | 2.75 ms | ±0.28% | 2.83 ms | 2.65 ms | 7.25 ms | 363.18 ops/s | 19.63× slower |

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