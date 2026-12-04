---
name: trifle-stats-ruby
description: Implement or debug time-series metrics with the Ruby trifle-stats gem and Trifle::Stats, including driver configuration, Track, Assert, Values, and Series.
---

# Trifle Stats in Ruby

Add `gem 'trifle-stats'` to the Gemfile. Use the `trifle-stats` skill for metric keys, payload design, and bucket semantics.

## Track and query an event

```ruby
require 'trifle/stats'

config = Trifle::Stats::Configuration.new
config.driver = Trifle::Stats::Driver::Process.new
config.time_zone = 'UTC'
config.granularities = %w[1h]
config.buffer_enabled = false

key = 'event::orders'
at = Time.utc(2026, 2, 10, 12, 5)
elapsed_ms = 125
Trifle::Stats.track(
  key: key, at: at, config: config,
  values: { count: 1, duration_ms: { count: 1, sum: elapsed_ms, square: elapsed_ms**2 } }
)

window = { key: key, from: at - 3600, to: at + 3600, granularity: '1h', config: config }
result = Trifle::Stats.values(**window, skip_blanks: true)
puts result[:values].inspect

series = Trifle::Stats.series(**window)
puts series.aggregate.sum(path: 'count').inspect
```

- Use `Trifle::Stats.configure { |config| … }` when the application should use a default configuration. Keep the explicit `config:` argument for isolated configurations.
- `assert(key:, at:, values:, config:)` sets the supplied values in the configured buckets. `beam` and `scan` are for status on supported drivers. The Ruby Process driver is for time-series examples and its status methods are stubs.
- A database driver uses the host application's connection. For example, use `Trifle::Stats::Driver::Postgres.new(ActiveRecord::Base.connection)` with an initialized schema. For App ingestion, the API driver takes `token:` and `project_id:`.
- Buffering is enabled by default. For short jobs requiring a final flush, use `config.reset_buffer!`. See [Ruby configuration and drivers](https://docs.trifle.io/trifle-stats-rb/).
