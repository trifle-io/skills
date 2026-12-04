---
name: trifle-api
description: Use the Trifle App HTTP API or the trifle CLI to authenticate, select sources, write or query metrics, read traces and attachments, manage App resources, or work directly with a local metrics database.
---

# Trifle App API and CLI

## Connect to the App

- Use the App origin for `TRIFLE_URL` (for example, `https://app.trifle.io`). Raw HTTP routes start with `/api/v1`. Set `--url` or `TRIFLE_URL` for the CLI.
- Use an organization API token as `Authorization: Bearer …` over HTTP or `TRIFLE_TOKEN` for CLI data commands. Supply `X-Trifle-Source-Id` for source-bound HTTP routes or `--source-id` / `TRIFLE_SOURCE_ID` for the CLI.
- Select a Project source for metric ingestion, a Project or Database source for metric reads, and an active Traces-enabled Database source for trace reads.
- Data access uses per-source or wildcard read/write grants. Bootstrap management uses a separate `manage` permission. `trifle auth login` saves an organization token. `trifle source list` or `GET /api/v1/bootstrap/sources` with management access lists available sources. Use `GET /api/v1/source` for the selected source's configuration.
- Check the installed binary with `trifle --help` and `trifle <command> --help`. For direct database drivers, see [Local CLI and MCP](references/cli.md).

## Write and read metrics

The following examples show the same operation over HTTP and CLI. Run the write using one interface. Both send an increment for the same event.

```sh
curl --fail-with-body "$TRIFLE_URL/api/v1/metrics" \
  -H "Authorization: Bearer $TRIFLE_TOKEN" \
  -H "X-Trifle-Source-Id: $TRIFLE_SOURCE_ID" \
  -H 'Content-Type: application/json' \
  --data '{"key":"event::signup","at":"2026-02-10T12:00:00Z","values":{"count":1}}'

trifle metrics push --driver api --key event::signup \
  --at 2026-02-10T12:00:00Z --values '{"count":1}'
```

HTTP defaults to `track`. For an App snapshot, send `"operation":"assert"` in the HTTP body. CLI `metrics push --mode assert` applies to direct database drivers. Pass ISO 8601 timestamps with offsets and a granularity supported by the source. Consult the `trifle-stats` skill when designing payloads.

```sh
curl --fail-with-body --get "$TRIFLE_URL/api/v1/metrics" \
  -H "Authorization: Bearer $TRIFLE_TOKEN" \
  -H "X-Trifle-Source-Id: $TRIFLE_SOURCE_ID" \
  --data-urlencode 'key=event::signup' --data-urlencode 'granularity=1h' \
  --data-urlencode 'from=2026-02-10T00:00:00Z' \
  --data-urlencode 'to=2026-02-11T00:00:00Z'

trifle metrics get --driver api --key event::signup --granularity 1h \
  --from 2026-02-10T00:00:00Z --to 2026-02-11T00:00:00Z
```

Use `trifle metrics keys` to discover keys. For summaries and presentation, use `POST /api/v1/metrics/query` or `trifle metrics aggregate`, `timeline`, and `category`. The query endpoint requires read access.

## Read traces

```sh
curl --fail-with-body --get "$TRIFLE_URL/api/v1/traces" \
  -H "Authorization: Bearer $TRIFLE_TOKEN" \
  -H "X-Trifle-Source-Id: $TRIFLE_SOURCE_ID" \
  --data-urlencode 'path=jobs/calculation' --data-urlencode 'tags[]=customer:42'

trifle traces search --path jobs/calculation --tag customer:42
```

- `trifle traces get|entries|attachments|download` use `--reference`. The corresponding HTTP routes are `GET /traces/{reference}`, `/entries`, `/attachments`, and `/attachments/{attachment_id}` under `/api/v1`.
- Continue search with `pagination.next_cursor` as `cursor` / `--cursor` and keep the source and filters the same. Continue entries with `pagination.next.part` and `.row` as `part` and `row` / `--part` and `--row`. Continue attachments with `pagination.next_after_part` as `after_part` / `--after-part`. Continue through empty pages when a continuation is present.
- Download using the attachment ID returned by entries or attachment listing. The CLI accepts `--attachment-id ID --output ./file` or `--output -` to stream bytes. For trace instrumentation, use the Ruby or Elixir Traces skill.

## Manage App resources

- Use `/api/v1/bootstrap/*` for login, organizations, source provisioning, and tokens. In the CLI, use `trifle auth`, `trifle source`, and `trifle token`. For CLI management commands, use the saved login or pass the organization token via `--user-token` / `TRIFLE_USER_TOKEN`. Bootstrap endpoints that require management take a token with `manage`.
- Use the API or `trifle transponders` to manage transponders for a selected source. Use the App HTTP API for dashboard and monitor CRUD, with organization token grants for the resource's source.
- For endpoint request bodies and responses, read the [App API docs](https://docs.trifle.io/trifle-app/api/) and [OpenAPI spec](https://docs.trifle.io/trifle-app/api/openapi.yaml). For command flags and supported output formats, see [CLI usage](https://docs.trifle.io/trifle-cli/usage).
