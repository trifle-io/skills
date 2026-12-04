---
name: trifle-stats-elixir
description: Implement or debug time-series metrics with the Elixir trifle_stats package and Trifle.Stats, including explicit configuration, Track, Assert, Values, and Series.
---

# Trifle Stats in Elixir

Use the application's existing `trifle_stats` Mix dependency or add `{:trifle_stats, "~> 2.0"}` to a new project. Use the `trifle-stats` skill for metric keys, payload design, and bucket semantics.

## Track and query an event

```elixir
alias Trifle.Stats
alias Trifle.Stats.{Configuration, Driver, Series}

{:ok, pid} = Driver.Process.start_link()
config =
  Configuration.configure(Driver.Process.new(pid),
    time_zone: "Etc/UTC",
    time_zone_database: Calendar.UTCOnlyTimeZoneDatabase,
    track_granularities: ["1h"],
    buffer_enabled: false
  )

key = "event::orders"
at = ~U[2026-02-10 12:05:00Z]
elapsed_ms = 125
payload = %{count: 1, duration_ms: %{count: 1, sum: elapsed_ms, square: elapsed_ms * elapsed_ms}}
Stats.track(key, at, payload, config)

result =
  Stats.values(key, DateTime.add(at, -3600, :second), DateTime.add(at, 3600, :second),
    "1h", config, skip_blanks: true)

IO.inspect(result.values)
IO.inspect(result |> Stats.series() |> Series.aggregate_sum("count"))
```

- `Stats.configure(driver: driver, track_granularities: …)` stores a global configuration. When using an explicit configuration, pass it to both writes and reads.
- `Stats.assert(key, at, values, config)` sets bucketed values. Use `Stats.beam(key, at, values, config)` and `Stats.scan(key, config)` for status on supported drivers.
- Pass the host application's connection to its database driver. For App ingestion, use `Driver.Api.new(token, project_id)`.
- Set `buffer_enabled: false` when testing write-through behavior. For named zones beyond `Etc/UTC`, configure Elixir's default timezone database and use the same zone and compatible timezone data as existing writers. See [Elixir configuration and drivers](https://docs.trifle.io/trifle-stats-ex/).
