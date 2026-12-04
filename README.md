# Trifle Skills

Agent skills for the [Trifle](https://trifle.io) ecosystem.

## Skills

| Skill | What it teaches |
|-------|----------------|
| [trifle-api](trifle-cli/skills/trifle-api/SKILL.md) | App HTTP API and CLI workflows for metrics, traces, tokens, and sources. Includes direct database and MCP usage. |
| [trifle-stats](trifle-stats/skills/trifle-stats/SKILL.md) | Shared metric keys, payload design, query paths, and Nocturnal bucketing. |
| [trifle-stats-ruby](trifle-stats/skills/trifle-stats-ruby/SKILL.md), [trifle-stats-elixir](trifle-stats/skills/trifle-stats-elixir/SKILL.md), [trifle-stats-go](trifle-stats/skills/trifle-stats-go/SKILL.md) | Stats setup and runnable examples for each language. |
| [trifle-traces](trifle-traces/skills/trifle-traces/SKILL.md) | Shared execution tracing, lifecycle, and persistence concepts. |
| [trifle-traces-ruby](trifle-traces/skills/trifle-traces-ruby/SKILL.md), [trifle-traces-elixir](trifle-traces/skills/trifle-traces-elixir/SKILL.md) | Traces setup, framework integrations, and runnable examples. |

## Install

### npx (recommended)

Run the interactive installer with npm/npx:

```sh
npx -y @trifle-io/install
```

The installer asks which agent to use, where to install, and which skills to copy.

For non-interactive installs, pass a target:

```sh
npx -y @trifle-io/install install codex
```

Project-local agents use the current directory by default:

```sh
npx -y @trifle-io/install install claude
npx -y @trifle-io/install install cursor
npx -y @trifle-io/install install windsurf
npx -y @trifle-io/install install cline
npx -y @trifle-io/install install hermes
npx -y @trifle-io/install install pi
npx -y @trifle-io/install install pi-project
```

Select a skill with `--skill`. Selecting a language skill also installs its shared concepts.

```sh
npx -y @trifle-io/install install codex --skill trifle-stats-go
```

Use `--dir` to install into a different project root. For Codex, `--dir` overrides `$CODEX_HOME`.

```sh
npx -y @trifle-io/install install claude --dir /path/to/project
npx -y @trifle-io/install install codex --dir /path/to/codex-home
```

The installer refuses to overwrite changed files. Re-run with `--force` when you want to replace an existing install:

```sh
npx -y @trifle-io/install install codex --force
```

After installing, restart Codex to pick up new skills.

`--skill trifle-cli` remains an alias for `trifle-api`. If you previously installed a standalone `trifle-cli` skill or rule, remove that old copy when you switch to `trifle-api`.

### Claude Code marketplace

Each marketplace plugin installs its skill group. The `trifle-cli` plugin provides `trifle-api`.

```sh
/plugin marketplace add trifle-io/skills
/plugin install trifle-stats@trifle-io/skills
/plugin install trifle-traces@trifle-io/skills
/plugin install trifle-cli@trifle-io/skills
```

### Install from a checkout

Run the installer directly from this repository to install the checkout's current skills.

```sh
node bin/trifle-skills.js install codex --skill trifle-traces-elixir
node bin/trifle-skills.js install cursor --skill trifle-api
```

For manual installation in an [Agent Skills](https://agentskills.io) directory, copy the complete skill directories from `trifle-cli/skills/`, `trifle-stats/skills/`, or `trifle-traces/skills/` to your agent's skills directory. Include the matching shared concepts skill when copying a language skill. Use the installer for Cursor and Windsurf rules so referenced content ships with the rule.

## Documentation

Full Trifle documentation at **[docs.trifle.io](https://docs.trifle.io)**

## Trifle Ecosystem

| Component | What it does |
|-----------|-------------|
| **[Trifle App](https://trifle.io/product/app)** | Dashboards, alerts, scheduled reports, AI-powered chat. Cloud or self-hosted. |
| **[Trifle CLI](https://github.com/trifle-io/trifle-cli)** | Query and push metrics from the terminal. MCP server mode for AI agents. |
| **[Trifle::Stats (Ruby)](https://github.com/trifle-io/trifle-stats)** | Time-series metrics library for Ruby. |
| **[Trifle.Stats (Elixir)](https://github.com/trifle-io/trifle_stats)** | Time-series metrics library for Elixir. |
| **[Trifle Stats (Go)](https://github.com/trifle-io/trifle_stats_go)** | Time-series metrics library for Go. |
| **[Trifle::Traces (Ruby)](https://github.com/trifle-io/trifle-traces)** | Structured execution tracing for Ruby jobs and requests. |
| **[Trifle.Traces (Elixir)](https://github.com/trifle-io/trifle_traces)** | Structured execution tracing for Elixir jobs and requests. |

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/trifle-io/skills.

## License

Available under the [MIT License](https://opensource.org/licenses/MIT).
