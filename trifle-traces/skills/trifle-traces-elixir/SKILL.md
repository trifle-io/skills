---
name: trifle-traces-elixir
description: Instrument Elixir jobs, requests, and Tasks with trifle_traces and Trifle.Traces. Covers with_tracer, attach, Phoenix, Plug, Oban, and persistence.
---

# Trifle Traces in Elixir

Use the application's existing `trifle_traces` Mix dependency. For the 2.0 release candidate, the App uses this Git dependency. Use `trifle-traces` for shared instrumentation choices.

```elixir
{:trifle_traces,
 github: "trifle-io/trifle_traces",
 ref: "fa85b27313de5f1a28378406caf44b8686be98b7"}
```

## Trace a job with concurrent work

```elixir
alias Trifle.Traces
alias Trifle.Traces.Driver

Traces.configure(
  index_driver: Driver.Index.Memory.new(),
  data_driver: Driver.Data.Memory.new()
)

result =
  Traces.with_tracer("jobs/orders/sync", fn ->
    Traces.tag("store:42")
    Traces.trace("Validate orders", head: true)
    ready = Traces.trace("Orders ready?", fn -> true end)

    if ready do
      tracer = Traces.current_tracer()

      Task.async(fn ->
        Traces.attach(tracer, fn ->
          Traces.trace("Sync result", fn -> %{synced: 3} end)
        end)
      end)
      |> Task.await()
    end
  end)

IO.inspect(result)
```

- `with_tracer/2,3` owns the lifecycle, returns the function result, and records and re-raises failures. Use `Traces.fail()` or `Traces.warn()` when business logic handles an outcome itself.
- The current tracer binding is process-local. Capture its PID before spawning a Task, use `attach/2` inside the Task, and finish the work before the owning trace wraps up.
- For Phoenix and Oban, run `Trifle.Traces.Phoenix` or `Trifle.Traces.Oban` in the supervision tree. Use `Trifle.Traces.Plug.wrap/3` for a generic Plug endpoint.
- Use `Traces.search(segment: "jobs/orders")` to find a stored trace and `Traces.payload(record)` to read its entries. Choose persistent index and data drivers for production. See the [Elixir Traces docs](https://docs.trifle.io/trifle-traces-ex/).
