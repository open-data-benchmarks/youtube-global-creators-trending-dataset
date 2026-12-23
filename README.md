# YouTube Global Creators & Trending Videos Statistics Dataset (ZSTD Parquet)

[![Format: ZSTD Parquet](https://img.shields.io/badge/Format-ZSTD%20Parquet-2563eb.svg)](dist/)
[![Records](https://img.shields.io/badge/Records-926-16a34a.svg)](data/sample_1k.csv)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25296259-0ea5e9.svg)](https://doi.org/10.5281/zenodo.25296259)
[![License](https://img.shields.io/badge/License-Apache--2.0-f59e0b.svg)](#provenance--attribution)

> **Ready-to-query columnar ZSTD Parquet dataset (926 records, 28 typed columns)** with zero ETL overhead in DuckDB, Polars, and Pandas.
> Full interactive benchmarks, 156-platform / 1,142-capability live telemetry, and reproducible scripts: **[BestDataAPI Open Datasets](https://bestdataapi.com/datasets/?ref=g3-gh-ytglob-a)** · **[MIT Benchmark Harness](https://github.com/open-data-benchmarks/data-api-benchmark-harness)**.
> Need **live real-time production API / MCP access** beyond static historical snapshots? Try **[EveryInfra Unified 156-platform / 1,142-Capability Data API ($0.56/1K USD, $0/mo min)](https://everyinfra.com/en/pricing?ref=g3-gh-ytglob-a&utm_source=github&utm_medium=dataset&utm_campaign=g3)**.

## 1-Line DuckDB Quickstart

```sql
SELECT * FROM read_parquet('dist/global_youtube_statistics.parquet') LIMIT 20;
```

```python
import duckdb
df = duckdb.sql("SELECT * FROM read_parquet('dist/global_youtube_statistics.parquet') LIMIT 100").df()
print(df.head())
```

## Live 5-Row Sample Preview (`dist/global_youtube_statistics.parquet`)

| rank | Youtuber | subscribers | video views | category | Title |
| --- | --- | --- | --- | --- | --- |
| 1 | T-Series | 245000000 | 228000000000.0 | Music | T-Series |
| 2 | YouTube Movies | 170000000 | 0.0 | Film & Animation | youtubemovies |
| 3 | MrBeast | 166000000 | 28368841870.0 | Entertainment | MrBeast |
| 4 | Cocomelon - Nursery Rhymes | 162000000 | 164000000000.0 | Education | Cocomelon - Nursery Rhymes |
| 5 | SET India | 159000000 | 148000000000.0 | Shows | SET India |

## Packaged Files

- `dist/global_youtube_statistics.parquet` (0.06 MB ZSTD Parquet)
- `data/sample_1k.csv` — 1,000-row UTF-8 CSV preview sample

## Companion Research & Permanent DOIs

1. *2026 Web & Social Data API Price & Reliability Index (156 platforms / 1,142 Capabilities, Dec 2026 edition)* — CERN Zenodo DOI: [`10.5281/zenodo.25296259`](https://doi.org/10.5281/zenodo.25296259)
2. *Self-Healing Tool Calls for Coding Agents (live production Calls, automatic multi-source failover, 10,644 Live MCP Calls)* — CERN Zenodo DOI: [`10.5281/zenodo.25315581`](https://doi.org/10.5281/zenodo.25315581)
3. *Cross-Platform Anti-Bot Latency & Availability Dynamics Across 156 platforms* — CERN Zenodo DOI: [`10.5281/zenodo.25315587`](https://doi.org/10.5281/zenodo.25315587)
4. **Live Cost & MCP Benchmarks**: [API Pricing Index](https://apipricingindex.com/) · [MCPServerRank](https://mcpserverrank.com/) · [Hugging Face Mirror](https://huggingface.co/datasets/everyinfra/youtube-global-creators-trending-dataset)

## Provenance & Attribution

- Repackaged into ZSTD Parquet from public Kaggle dataset `nelgiriyewithana/global-youtube-statistics-2023` (original license & credit preserved).
- Standardized into ZSTD Parquet with UTF-8 normalization by **Open Data Benchmarks** (`open-data-benchmarks`).
