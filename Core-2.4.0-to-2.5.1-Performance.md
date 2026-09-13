# Core 2.4.0 to 2.5.1 performance comparison

This page compares `@lint-md/core` tags `v2.4.0` and `v2.5.1`.

The test checks elapsed time and peak resident memory.
Each version uses an isolated Git worktree and the same test driver.

## Compared versions

| Version | Commit |
| --- | --- |
| `v2.4.0` | `2a661b7c4d3bbab4c353ecdbc4f2dc6da30ea153` |
| `v2.5.1` | `aac656f04ba0473149321e2c5a534eaffef7df21` |

The `v2.5.1` tag was local during this test.
The main repository did not contain this tag when this page was published.

## Test environment

- Date: 2026-09-13.
- Node.js: v24.15.0.
- npm: 11.12.1.
- Platform: Linux x64 under WSL2.
- CPU: AMD Ryzen 7 8745HS.
- CPU layout: 8 cores and 16 threads.
- Input encoding: UTF-8.
- Fix computation: disabled.

Both versions used the same installed dependencies.
Both versions used separate CommonJS builds.

## Method

The elapsed-time test used three independent Node.js processes per version.
Each process used five warmup runs.
Each process then collected 15 measured samples.
The table uses the median of the three process medians.

The memory test used five independent Node.js processes per version.
Each process ran one measured operation.
The table uses median peak RSS.

The driver alternated version order between process runs.
This reduced order bias from host load.

## Test cases

| Case | Input | Rules |
| --- | --- | --- |
| Low-density scan | 256 KiB of Chinese text with no matches | Six text-scanner rules |
| High-density scan | 64 KiB with alphabet, number, punctuation, and ellipsis matches | Six text-scanner rules |
| Clean ellipsis | 1 MiB with no ellipsis candidates | `use-standard-ellipsis` |
| Dense ellipsis | 64 KiB with many ellipsis candidates | `use-standard-ellipsis` |
| Mixed Markdown | 64 KiB with titles, lists, links, quotes, and inline code | All default rules |

The six text-scanner rules were:

- `use-standard-ellipsis`.
- `no-half-width-punctuation`.
- `no-full-width-number`.
- `space-around-alphabet`.
- `space-around-number`.
- `no-special-characters`.

## Elapsed time

Lower values are better.

| Case | v2.4.0 | v2.5.1 | Change |
| --- | ---: | ---: | ---: |
| Low-density scan | 298.11 ms | 12.84 ms | 95.7% lower, 23.2 times faster |
| High-density scan | 152.15 ms | 19.02 ms | 87.5% lower, 8.0 times faster |
| Clean ellipsis | 27.14 ms | 28.27 ms | 4.2% higher |
| Dense ellipsis | 8.14 ms | 7.33 ms | 10.0% lower |
| Mixed Markdown | 223.31 ms | 114.45 ms | 48.8% lower, 1.95 times faster |

The clean ellipsis difference is within a five-percent noise band.
This result does not show a clear regression.

## Peak RSS

Lower values are better.

| Case | v2.4.0 | v2.5.1 | Change |
| --- | ---: | ---: | ---: |
| Low-density scan | 224.6 MiB | 60.5 MiB | 73.1% lower |
| High-density scan | 168.7 MiB | 82.7 MiB | 51.0% lower |
| Clean ellipsis | 59.8 MiB | 59.7 MiB | No material change |
| Dense ellipsis | 69.0 MiB | 68.4 MiB | 0.9% lower |
| Mixed Markdown | 208.0 MiB | 120.6 MiB | 42.0% lower |

## Output consistency

Both versions produced the same report count in every case.

| Case | Reports per operation |
| --- | ---: |
| Low-density scan | 0 |
| High-density scan | 16,856 |
| Clean ellipsis | 0 |
| Dense ellipsis | 5,316 |
| Mixed Markdown | 3,487 |

The performance changes do not result from less lint work.

## Main changes after 2.4.0

- Text rules share character classification results.
- `TextScanner` does not create unused location objects.
- Report handling reuses normalized locations.
- The ellipsis rule scans candidates once.
- `runLint` stores report severity during execution.

## Findings

- Version 2.5.1 is 1.95 times faster for the mixed workload.
- Version 2.5.1 uses 42.0% less peak RSS for the mixed workload.
- Scanner-heavy inputs show the largest improvements.
- Clean ellipsis performance has no clear material change.
- The result covers one host and five synthetic inputs.

Use application workloads before setting production capacity limits.
