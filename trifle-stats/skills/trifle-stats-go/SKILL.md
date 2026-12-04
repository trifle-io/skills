---
name: trifle-stats-go
description: Implement or debug time-series metrics in Go with the trifle_stats_go/v2 module, including driver configuration, Track, Assert, Values, and Series.
---

# Trifle Stats in Go

Install with `go get github.com/trifle-io/trifle_stats_go/v2`. Use the `trifle-stats` skill for metric keys, payload design, and bucket semantics.

## Track and query an event

```go
package main

import (
    "context"
    "fmt"
    "log"
    "time"

    triflestats "github.com/trifle-io/trifle_stats_go/v2"
)

func main() {
    ctx := context.Background()
    cfg := triflestats.DefaultConfig()
    cfg.Driver = triflestats.NewProcessDriver()
    cfg.TimeZone = "UTC"
    cfg.Granularities = []string{"1h"}
    cfg.BufferEnabled = false

    key := "event::orders"
    at := time.Date(2026, time.February, 10, 12, 5, 0, 0, time.UTC)
    elapsedMS := 125
    payload := map[string]any{
        "count": 1,
        "duration_ms": map[string]any{
            "count": 1, "sum": elapsedMS, "square": elapsedMS * elapsedMS,
        },
    }
    if err := triflestats.Track(ctx, cfg, key, at, payload); err != nil {
        log.Fatal(err)
    }
    result, err := triflestats.Values(ctx, cfg, key, at.Add(-time.Hour), at.Add(time.Hour), "1h", true)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(result.Values)
}
```

- Pass the same `*Config` to `Track`, `Assert`, `Values`, `Beam`, and `Scan`. Use `SeriesFromResult(result)` for aggregations, transformations, and output formatting.
- For a persistent driver, pass the application database handle to its constructor and initialize storage where the driver requires it. For App ingestion, `NewAPIDriver(token, projectID, …)` uses the Project ID as the source header.
- Buffering is enabled by default. Use `cfg.ShutdownBuffer()` before a short-lived process exits, or disable buffering for immediate write-through in tests. See [Go configuration and drivers](https://docs.trifle.io/trifle-stats-go/).
