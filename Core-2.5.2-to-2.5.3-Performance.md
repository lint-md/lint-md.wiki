# Core 2.5.2 to 2.5.3 performance comparison

This page compares `@lint-md/core` tags `v2.5.2` and `v2.5.3`.

The test measures elapsed time and peak resident memory.
Both versions use the core 2.5.3 benchmark harness.

## Compared versions

| Version | Commit | Parser |
| --- | --- | --- |
| `v2.5.2` | `829dd8f79b59db044afa84e7868e20f7266cc542` | `@lint-md/parser@0.2.1` |
| `v2.5.3` | `eecb933e5dec470a302198ce1c98f0bc51be859d` | `@lint-md/parser@0.3.1` |

Parser 0.2.1 matches the current CLI lock file.
Parser 0.3.1 matches the core 2.5.3 package dependency.

## Test environment

- Date: 2026-09-26.
- Node.js: v24.15.0.
- npm: 11.12.1.
- Platform: Linux x64 under WSL2.
- CPU: AMD Ryzen 7 8745HS.
- CPU layout: 8 cores and 16 threads.
- Input encoding: UTF-8.

Both versions used isolated source trees.
Each source tree used a separate CommonJS build.
The scenario order changed between version pairs.

## Method

The main cases used seven independent child processes per version.
Each child process used one warmup operation.
The tables show the average measured wall time.

The long-code case used three child processes without selector warmup.
The focused microbenchmarks used seven samples and report the median.

The harness checked report counts, fix rounds, and convergence results.

## End-to-end core results

Lower values are better.

| Shape and case | Input | Core 2.5.2 | Core 2.5.3 | Change |
| --- | ---: | ---: | ---: | ---: |
| Mixed Markdown, parser only | 256 KiB | 1,267.2 ms | 481.9 ms | 62.0% lower |
| Mixed Markdown, all rules | 256 KiB | 1,333.5 ms | 494.3 ms | 62.9% lower |
| High match density, all rules | 64 KiB | 46.6 ms | 40.6 ms | 12.9% lower |
| Overlapping fixes, fix mode | 64 KiB | 37.8 ms | 32.2 ms | 14.7% lower |
| Large code block, `no-long-code` selector | 10 MiB | 6.16 ms | 3.05 ms | 50.4% lower |

The report counts matched for both versions.
The fix case produced 5,042 reports in two rounds.
Both versions reached stable convergence.

## Peak RSS

Lower values are better.

| Shape and case | Core 2.5.2 | Core 2.5.3 | Change |
| --- | ---: | ---: | ---: |
| Mixed Markdown, parser only | 300.9 MiB | 337.3 MiB | 12.1% higher |
| Mixed Markdown, all rules | 304.1 MiB | 336.5 MiB | 10.7% higher |
| High match density, all rules | 105.4 MiB | 104.0 MiB | 1.3% lower |
| Overlapping fixes, fix mode | 81.0 MiB | 80.7 MiB | 0.4% lower |

The mixed Markdown result shows a speed and memory tradeoff.
The other measured shapes keep peak RSS effectively unchanged.

## SourceCode index benchmark

Core 2.5.3 builds the line-start index on its first use.

| Input | Core 2.5.2 create | Core 2.5.3 create | First position change |
| ---: | ---: | ---: | ---: |
| 64 KiB | 0.292066 ms | 0.000115 ms | 1.0% lower |
| 256 KiB | 1.902948 ms | 0.000075 ms | 2.6% higher |
| 1 MiB | 7.069443 ms | 0.000050 ms | 1.0% lower |

The change removes index work when a run does not request a position.
The first position lookup still pays the index build cost.

## Space-around-link benchmark

This benchmark uses many sibling links in one paragraph.

| Links | Siblings | Core 2.5.2 | Core 2.5.3 | Change |
| ---: | ---: | ---: | ---: | ---: |
| 1,000 | 2,001 | 2.243 ms | 2.372 ms | 5.8% higher |
| 5,000 | 10,001 | 17.616 ms | 8.308 ms | 52.8% lower |
| 10,000 | 20,001 | 60.122 ms | 18.879 ms | 68.6% lower |

The sibling index improves scaling for large sibling lists.
The 1,000-link result remains within microbenchmark noise.

## Findings

- Parser 0.3.1 causes most of the mixed Markdown speed gain.
- High diagnostic density improves by approximately 13%.
- Fix mode improves by approximately 15% in the measured shape.
- The `no-long-code` selector improves by approximately 50%.
- Large sibling lists receive the largest rule-specific gain.
- Mixed Markdown peak RSS increases by approximately 11% to 12%.
- The performance change depends on the Markdown shape.

Core 2.5.3 is faster in every end-to-end case in this comparison.
Monitor memory when processing large, complex Markdown documents.

## Limits

- The test uses one host.
- The test uses synthetic inputs.
- Process peak RSS includes parser setup and runtime overhead.
- The microbenchmarks do not represent typical document structure.

Use application workloads before setting production capacity limits.
