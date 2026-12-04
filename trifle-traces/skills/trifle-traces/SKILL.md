---
name: trifle-traces
description: Design or review structured execution traces with Trifle Traces. Covers trace lifecycle, decisions, external calls, errors, tags, artifacts, and persistence across Ruby and Elixir.
---

# Trifle Traces concepts

## Instrument a run

- Use one tracer per request or job and a stable slash-delimited key such as `jobs/orders/sync`. Tag relevant entities with stable values such as `store:42` so you can find a run across job types.
- Mark major phases with headers. Capture the result of decisions that change execution, such as validation, skipped work, retries, and fallbacks. Use loop or pagination markers when they help explain progress and termination.
- Wrap significant work in a block or function trace when its return value is safe to record. For external calls, capture enough context to diagnose what happened, such as the operation, status, duration, and request ID. Trace a redacted summary for sensitive or large results.
- Use debug entries for verbose details and record failed steps as errors. Set the overall trace outcome separately for recoverable warnings and failures. Preserve the original error or return value.
- Finalize once when the work ends. Prefer the runtime integration that owns the request or job lifecycle. Use explicit context propagation across asynchronous boundaries where the runtime requires it.

## Persist and inspect

- Traces 2.0 splits searchable metadata from entry and attachment payloads. Configure both drivers for persistence. Ruby and Elixir share compatible PostgreSQL index schemas, MongoDB index documents, and File/S3 payload layouts when configured for the same storage.
- Use live mode for progress while a trace runs. Deferred mode delays persistence until finalization and only runs the wrapup callback.
- Use attachments for useful files. Automated persistence can delete source files after successful final writes. Pass `cleanup: false` for a file the caller needs to keep.
- Verify a completed trace tells you what ran, why it took a branch, where it failed, and how to find related runs.

Use `trifle-traces-ruby` or `trifle-traces-elixir` for instrumentation and storage setup. Use `trifle-api` to search and read traces already exposed by the App.
