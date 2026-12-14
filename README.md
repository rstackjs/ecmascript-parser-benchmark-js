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
| **SWC Next** | **26.09 ms** | **±1.90%** | **27.12 ms** | **23.84 ms** | **68.72 ms** | **38.32 ops/s** | **baseline** |
| Oxc (raw transfer) | 38.18 ms | ±3.16% | 37.64 ms | 26.83 ms | 78.76 ms | 26.19 ops/s | 1.46× slower |
| Yuku | 38.49 ms | ±0.73% | 37.02 ms | 33.47 ms | 44.71 ms | 25.98 ops/s | 1.48× slower |
| Babel | 141.00 ms | ±2.23% | 145.65 ms | 130.33 ms | 203.36 ms | 7.09 ops/s | 5.40× slower |
| Acorn | 150.68 ms | ±1.56% | 154.43 ms | 142.60 ms | 189.26 ms | 6.64 ops/s | 5.77× slower |
| Oxc | 217.80 ms | ±2.12% | 225.58 ms | 205.72 ms | 283.97 ms | 4.59 ops/s | 8.35× slower |
| SWC | 445.58 ms | ±1.07% | 454.21 ms | 433.87 ms | 521.66 ms | 2.24 ops/s | 17.08× slower |

### [checker.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/checker.ts)

**File size:** 2.95 MB

![Bar chart comparing npm parser speeds for checker.ts](charts/checker.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **10.99 ms** | **±1.09%** | **11.90 ms** | **10.43 ms** | **25.81 ms** | **91.02 ops/s** | **baseline** |
| Yuku | 11.61 ms | ±0.97% | 12.75 ms | 9.99 ms | 28.81 ms | 86.13 ops/s | 1.06× slower |
| Oxc (raw transfer) | 14.11 ms | ±3.30% | 18.44 ms | 13.09 ms | 58.75 ms | 70.87 ops/s | 1.28× slower |
| Babel | 45.93 ms | ±0.97% | 46.71 ms | 41.14 ms | 61.27 ms | 21.77 ops/s | 4.18× slower |
| Oxc | 83.26 ms | ±1.52% | 81.47 ms | 71.75 ms | 95.64 ms | 12.01 ops/s | 7.58× slower |
| SWC | 128.61 ms | ±0.39% | 129.45 ms | 125.34 ms | 143.72 ms | 7.78 ops/s | 11.71× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [lib.dom.d.ts](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/lib.dom.d.ts)

**File size:** 2.24 MB

![Bar chart comparing npm parser speeds for lib.dom.d.ts](charts/lib_dom.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **4.08 ms** | **±0.46%** | **4.30 ms** | **3.89 ms** | **9.13 ms** | **245.38 ops/s** | **baseline** |
| Yuku | 4.17 ms | ±0.94% | 4.55 ms | 3.92 ms | 12.53 ms | 239.93 ops/s | 1.02× slower |
| Oxc (raw transfer) | 5.12 ms | ±1.85% | 6.45 ms | 4.54 ms | 31.83 ms | 195.22 ops/s | 1.26× slower |
| Babel | 13.02 ms | ±0.44% | 13.25 ms | 12.19 ms | 20.43 ms | 76.82 ops/s | 3.19× slower |
| Oxc | 29.73 ms | ±1.06% | 31.30 ms | 28.12 ms | 40.65 ms | 33.63 ops/s | 7.30× slower |
| SWC | 52.94 ms | ±0.45% | 54.02 ms | 51.89 ms | 69.52 ms | 18.89 ops/s | 12.99× slower |
| Acorn | Failed to parse | - | - | - | - | - | - |

### [react.js](https://raw.githubusercontent.com/yuku-toolchain/parser-benchmark-files/refs/heads/main/react.js)

**File size:** 0.07 MB

![Bar chart comparing npm parser speeds for react.js](charts/react.svg)

| Parser | Median | RME | Mean | Min | Max | Ops/sec | Relative |
|--------|--------|-----|------|-----|-----|---------|----------|
| **SWC Next** | **0.12 ms** | **±0.09%** | **0.12 ms** | **0.11 ms** | **1.82 ms** | **8124.60 ops/s** | **baseline** |
| Oxc (raw transfer) | 0.16 ms | ±5.18% | 0.30 ms | 0.13 ms | 24.71 ms | 6415.40 ops/s | 1.27× slower |
| Yuku | 0.16 ms | ±0.08% | 0.16 ms | 0.15 ms | 1.73 ms | 6243.48 ops/s | 1.30× slower |
| Babel | 0.58 ms | ±0.15% | 0.60 ms | 0.55 ms | 9.46 ms | 1711.11 ops/s | 4.75× slower |
| Acorn | 0.92 ms | ±0.18% | 0.93 ms | 0.85 ms | 3.45 ms | 1090.86 ops/s | 7.45× slower |
| Oxc | 1.32 ms | ±1.37% | 1.45 ms | 1.26 ms | 11.24 ms | 759.73 ops/s | 10.69× slower |
| SWC | 2.61 ms | ±0.24% | 2.65 ms | 2.52 ms | 5.57 ms | 383.08 ops/s | 21.21× slower |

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
