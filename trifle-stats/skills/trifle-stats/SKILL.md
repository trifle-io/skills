---
name: trifle-stats
description: Design or review Trifle Stats metrics across Ruby, Elixir, Go, the CLI, and the App API. Covers metric keys, payloads, bucket semantics, query paths, and cross-language storage compatibility.
---

# Trifle Stats concepts

## Choose the operation

- **Track** adds numeric values to each configured bucket containing the event time. Use it for event counts, totals, and distributions.
- **Assert** sets absolute values in those buckets. Use it for snapshots such as queue depth.
- **Values** reads a series of timestamps and payloads for a key, time range, and granularity. Choose a granularity configured by the writer. Use **Series** to aggregate or derive values from the result.
- **Beam** and **Scan** write and read the latest status on supported drivers. Status retains its original timestamp outside the time-bucketed series.

## Design the payload

- Give each metric a stable key such as `event::orders`. Keep Track and Assert payload leaves numeric. Put dimensions in keys or nested fields, such as `state.paid`.
- Start with an overall metric and a small number of bounded breakdowns. When the combinations grow, split into keys such as `event::orders::store::42` and `event::orders::provider::stripe`. Aim for fewer than roughly 500 flattened fields per metric and use two nested dimensions as a practical starting limit. These are design heuristics.
- Record counts alongside totals wherever you need rates, averages, or reconciliation. For each duration sample `n`, write `{"count":1,"sum":n,"square":n²}` using the same unit throughout. Aggregate the components before calculating `sum / count` or population standard deviation. For distributions, use named ranges and increment the matching range's count.
- When validating a query, inspect the raw bucket payload first. Check the metric key, stored value path, timestamp and granularity. Reconcile counts for breakdowns that partition the same events. Keep empty buckets for a continuous timeline, or use `skip_blanks` for sparse results.
- For fields containing literal dots or stars, check the value-path support of the deployed versions and align every reader and writer. See the [value path guide](https://docs.trifle.io/trifle-stats-go/guides/paths).

## Nocturnal bucketing

- Seconds, minutes, and hours use elapsed time. Days, weeks, months, quarters, and years follow the configured civil calendar. A spring DST jump skips missing hours and a fall transition can yield two buckets for the repeated hour.
- Dynamic intervals re-floor after each step based on the enclosing boundary. For example, `33m` re-anchors each hour, `6h` each day, and `7d` each year. Ambiguous calendar steps prefer the source UTC offset. Nonexistent targets move forward by the transition gap.
- Treat the IANA timezone and week start as part of the stored schema. Match granularities, timezone data, storage namespace, separator, identifier mode, and driver schema across implementations that share storage.
- When the timezone changes, keep the old configuration for historical reads and use a new namespace for new writes. Rebuild from source events if you need one rebucketed history. For DST gaps in queries, compare the read timeline's Unix timestamps against the write buckets.

## Implementation

Use `trifle-stats-ruby`, `trifle-stats-elixir`, or `trifle-stats-go` for runtime setup and examples. Use `trifle-api` for the App or CLI.
