# Assumption Hunter

[![CI](https://github.com/aryandas079/assumption-hunter/actions/workflows/ci.yml/badge.svg)](https://github.com/aryandas079/assumption-hunter/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/aryandas079/assumption-hunter)](https://github.com/aryandas079/assumption-hunter/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](pyproject.toml)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Find the assumptions that could derail a plan, design, or research proposal. Assumption Hunter helps Codex and Claude Code cite evidence for each premise, flag the most consequential unknowns, and propose a test that could change the decision. Save snapshots to see what changes on the next audit.

## What an audit looks like

> Use Assumption Hunter to stress-test this plan. Cite the evidence for each critical premise and suggest the smallest test that could change our decision.

Initial audit and ranking on the [synthetic receipt queue design](examples/receipt-queue.md) ([first snapshot](skills/assumption-hunter/assets/assumptions.example.json), `rank_assumptions.py`):

1. **`ASM-001` — score `12.5` (`untested`, `critical, unresolved`)**: "Redelivery of the same invoice job creates at most one receipt per invoice."
   - Evidence: cites `examples/receipt-queue.md:3-4`; no evidence recorded yet (`evidence: []`).
   - Smallest test (`20 minutes`): Deliver the same synthetic invoice job twice in a staging fixture (staging queue, synthetic invoice, outgoing email disabled) and count receipt records; fails if the fixture contains more than one receipt for the invoice.
2. **`ASM-002` — score `6` (`untested`)**: "The receipt worker drains a burst of 200 queued jobs in under ten minutes in staging."
   - Evidence: cites `examples/receipt-queue.md:5`; no evidence recorded yet (`evidence: []`).
   - Smallest test: Queue 200 synthetic jobs using a staging worker with the planned worker count and time the interval until the last successful completion; fails if the last job completes at or after ten minutes, or a job fails.

Changes in the [updated snapshot](examples/updated.json) (`compare_snapshots.py`):

- **`ASM-001`** — `evidence`, `falsification_test`, `status`, `uncertainty`: The staged redelivery record documents two receipts for the same invoice (`examples/receipt-queue.md:9-10`).
- Status moved from `untested` to `contradicted`; triage score moved from `12.5` to `2.5`; critical unresolved flag cleared.

## Install

The plugins include the skill and a local MCP server. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and make sure it is on your PATH before starting your host.

### Codex CLI

Run in your terminal:

```sh
codex plugin marketplace add aryandas079/assumption-hunter
codex plugin add assumption-hunter@assumption-hunter-marketplace
```

Open a new Codex session and type `$assumption-hunter`.

Install the [Codex CLI](https://learn.chatgpt.com/docs/cli) and check that `codex --version` works in your terminal. On Windows with Node.js installed, you can install the CLI with `npm.cmd install -g @openai/codex`. Open a new PowerShell window after installation so it picks up your PATH.

Having trouble on Windows? See Troubleshooting.

### Claude Code

Run inside a Claude Code session:

```text
/plugin marketplace add aryandas079/assumption-hunter
/plugin install assumption-hunter@assumption-hunter-marketplace
/reload-plugins
```

Type `/assumption-hunter:assumption-hunter`.

### Install just the skill

Download and extract the [skill ZIP](https://github.com/aryandas079/assumption-hunter/releases/latest/download/assumption-hunter-skill.zip). Copy the entire `assumption-hunter` folder into one of these locations inside the project you want to audit, then start a new session in that project.

| Host | Project location | Invoke |
| --- | --- | --- |
| Codex CLI or IDE | `.agents/skills/assumption-hunter/` | `$assumption-hunter` |
| Claude Code | `.claude/skills/assumption-hunter/` | `/assumption-hunter` |

The instructions work on their own. The offline scripts require Python 3.11 or later. If you clone the repo, the folder to copy is [`skills/assumption-hunter`](skills/assumption-hunter).

## Run your first audit

> Use Assumption Hunter to stress-test this plan. Cite the evidence for each critical premise and suggest the smallest test that could change our decision.

Ask it to save a snapshot if you want to track changes. On a later audit, provide the previous snapshot and ask what changed and why. The CLI can preserve history in the project's `.assumption-hunter/` directory. [Snapshot format and save commands](skills/assumption-hunter/references/state-format.md)

To see a complete example, read the [synthetic receipt queue design](examples/receipt-queue.md). The [first snapshot](skills/assumption-hunter/assets/assumptions.example.json) marks duplicate receipts as a possibility. The [updated snapshot](examples/updated.json) records a staged redelivery that produced two receipt rows.

## Use MCP on its own

If you installed a bundled plugin, its MCP server is already configured. For another local stdio client, clone the repo and configure the command below. Replace `/path/to/assumption-hunter` with the absolute path to your clone in both arguments.

```sh
uv run --locked --no-dev --extra mcp --project "/path/to/assumption-hunter" python "/path/to/assumption-hunter/skills/assumption-hunter/scripts/mcp_server.py"
```

For Codex, prefix the command with `codex mcp add assumption_hunter --`. For Claude Code, prefix it with `claude mcp add --transport stdio --scope user assumption_hunter --`. Open a new host session after registering it. [Codex MCP setup](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) · [Claude Code MCP setup](https://code.claude.com/docs/en/mcp)

The server exposes `get_audit_guide`, `validate_audit_snapshot`, `rank_audit_assumptions`, and `compare_audit_snapshots`. It takes snapshot JSON text and reads only its bundled guides. The host interprets evidence and makes audit judgments.

## Development

From the repository root:

```sh
uv sync --locked --extra mcp
uv run --locked --extra mcp ruff check .
uv run --locked --extra mcp pytest -q
```

Plugin manifests in `.claude-plugin/`, `.codex-plugin/`, and the repository root are maintained separately with no generator script: `.claude-plugin/marketplace.json` defines `assumption-hunter-marketplace` (`"source": "./"`).
`.claude-plugin/plugin.json` configures Claude Code via `config/claude-mcp.json` (`${CLAUDE_PLUGIN_ROOT}`), and `.codex-plugin/plugin.json` configures Codex via `./skills/` and `config/codex-mcp.json`.
Root `plugin.json` and `mcp.json` target the `agent-plugins.org` 1.0.0 schemas (`${PLUGIN_ROOT}` / `${PLUGIN_DATA}`), and `tests/test_mcp.py` tests `mcp.json`; the repo does not designate a single source manifest or document which host loads the root files.

[Audit methodology](skills/assumption-hunter/references/methodology.md) · [Evidence policy](skills/assumption-hunter/references/evidence-policy.md) · [Evaluation cases](examples/evaluation.md) · [Changelog](CHANGELOG.md)

## Troubleshooting

If a Windows reinstall reports a cache access error, run `codex plugin list --marketplace assumption-hunter-marketplace --json`. If Assumption Hunter is installed and enabled, start a new session to use it. Before reinstalling or updating, exit other Codex sessions that use Assumption Hunter so Windows can release the cached files.

## License

Assumption Hunter is open source under the [MIT License](LICENSE).
