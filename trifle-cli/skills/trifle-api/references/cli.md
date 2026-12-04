# Local CLI and MCP

## Metrics in SQLite

Use a direct database driver for offline analysis or when the data lives in a database you can connect to directly. The CLI supports SQLite, PostgreSQL, MySQL, Redis, and MongoDB. Direct database drivers use their database settings and skip App authentication.

```sh
trifle metrics setup --driver sqlite --db ./stats.db
trifle metrics push --driver sqlite --db ./stats.db --buffer-mode off \
  --key event::signup --at 2026-02-10T12:00:00Z --values '{"count":1}'
trifle metrics get --driver sqlite --db ./stats.db \
  --key event::signup --granularity 1h \
  --from 2026-02-10T00:00:00Z --to 2026-02-11T00:00:00Z --skip-blanks
```

- Keep database, table or collection, identifier mode, separator, timezone, week start, and granularities aligned with existing writers. Set `--granularities` for custom local buckets. Use `--buffer-mode off` for standalone writes that must persist before the command exits.
- Both bounds are required when specifying a metrics range. The CLI defaults to the last 24 hours when both are omitted.
- `metrics get` emits the raw JSON series. `keys`, `aggregate`, `timeline`, and `category` accept output formats such as JSON, table, and CSV. Use `metrics aggregate --value-path count --aggregator sum` to total events.
- Use flags for one-off commands and a named source in the [CLI config](https://docs.trifle.io/trifle-cli/configuration) for repeat use. Driver and connection options generally resolve from flags, then environment, then source config.
- To visualize a local SQLite file in the App, use `trifle source create database --display-name "SQLite Upload" --driver sqlite --sqlite-file ./stats.db` with management access.

## MCP

```sh
TRIFLE_DRIVER=sqlite TRIFLE_DB=./stats.db trifle mcp
TRIFLE_DRIVER=api TRIFLE_URL=https://app.trifle.io \
  TRIFLE_TOKEN="$TRIFLE_TOKEN" TRIFLE_SOURCE_ID="$TRIFLE_SOURCE_ID" trifle mcp
```

Configure the client to launch `trifle` with the `mcp` argument and the corresponding environment. Use an existing database for the SQLite example. For tools and resource schemas, see the [MCP reference](https://docs.trifle.io/trifle-cli/mcp).
