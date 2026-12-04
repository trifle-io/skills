---
name: trifle-traces-ruby
description: Instrument Ruby jobs and requests with the trifle-traces gem and Trifle::Traces. Covers manual lifecycles, Rails and Sidekiq integrations, and persistence.
---

# Trifle Traces in Ruby

Add `gem 'trifle-traces'` to the Gemfile. Use the 2.0 line for built-in driver persistence and use `trifle-traces` for shared instrumentation choices.

## Trace and read a job

```ruby
require 'trifle/traces'

traces = Trifle::Traces
config = Trifle::Traces::Configuration.new
config.index_driver = Trifle::Traces::Driver::Index::Memory.new
config.data_driver = Trifle::Traces::Driver::Data::Memory.new

previous_tracer = traces.tracer
tracer = Trifle::Traces::Tracer::Hash.new(key: 'jobs/orders/sync', config: config)

begin
  traces.tracer = tracer
  traces.tag('store:42')
  traces.trace('Validate orders', head: true)
  ready = traces.trace('Orders ready?') { true }
  traces.trace('Sync result') { { synced: 3 } } if ready
rescue StandardError => error
  traces.trace("Sync failed (#{error.class})", state: :error)
  traces.fail!
  raise
ensure
  begin
    tracer.wrapup
  ensure
    traces.tracer = previous_tracer
  end
end

record = traces.find(tracer.reference, config: config)
puts traces.payload(record, config: config).inspect
```

- `trace` with a block returns its result and records a serialized copy. `fail!` and `warn!` set the overall tracer state. `state:` on `trace` sets only that entry.
- For Sidekiq, register `Trifle::Traces::Middleware::Sidekiq` as server middleware and set the worker's `tracer_key`. For Rack and Rails controllers, use `Middleware::Rack` or `Middleware::RailsController`. Let the active middleware finalize the tracer.
- Use `Trifle::Traces.configure` for shared drivers and default mode. With persistent drivers configured, `find` reads metadata and `payload` loads entries. Use `search(segment:, tags:, …)` for related traces.
- For driver setup, callbacks, and framework APIs, see the [Ruby Traces docs](https://docs.trifle.io/trifle-traces/).
