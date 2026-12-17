# Changelog

All notable changes to Assumption Hunter are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Root `plugin.json` and `mcp.json` configured with `${PLUGIN_ROOT}` and `${PLUGIN_DATA}/venv` (with `python -B`) to keep the portable MCP runtime outside the plugin root, along with `test_portable_plugin_uses_separate_data_directory` in `tests/test_mcp.py`.
- Codex CLI installation prerequisite guidance (`codex --version` and Windows `npm.cmd install -g @openai/codex`) and Windows reinstall cache-error guidance (`codex plugin list --marketplace assumption-hunter-marketplace --json`) in `README.md`.
- MIT License badge in `README.md`.

### Changed

- Bumped package and plugin manifest versions from `0.1.0` to `0.1.1` in `pyproject.toml`, `uv.lock`, `.claude-plugin/plugin.json`, and `.codex-plugin/plugin.json`.
- Simplified the installation, usage, and development sections in `README.md`.
- Clarified Windows reinstall guidance in `README.md` to exit other Codex sessions using Assumption Hunter before reinstalling or updating.

### Fixed

- Updated `config/codex-mcp.json` to run `uv run --isolated` and `python -B` so Codex MCP runtime files stay out of the Windows plugin cache.

## [0.1.0] - 2026-11-23

### Added

- `assumption-hunter` Agent Skill (`skills/assumption-hunter/SKILL.md`), Codex interface metadata (`skills/assumption-hunter/agents/openai.yaml`), JSON Schema (`skills/assumption-hunter/assets/assumptions.schema.json`), sample snapshot (`skills/assumption-hunter/assets/assumptions.example.json`), and reference guides (`methodology.md`, `evidence-policy.md`, `report-template.md`, `state-format.md`, `examples.md`).
- Offline snapshot CLI scripts (`validate_state.py`, `rank_assumptions.py`, `compare_snapshots.py`, `save_snapshot.py`) backed by `state.py` and `cli.py`.
- Local stdio MCP server (`skills/assumption-hunter/scripts/mcp_server.py`) exposing `get_audit_guide`, `validate_audit_snapshot`, `rank_audit_assumptions`, `compare_audit_snapshots`, prompt `audit_assumptions`, and guide/example resources.
- Claude Code and Codex plugin/marketplace manifests (`.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`) with attribution metadata and MCP server configs (`config/claude-mcp.json`, `config/codex-mcp.json`).
- Standalone skill ZIP download instructions (`assumption-hunter-skill.zip`) in `README.md`.
- Synthetic receipt queue demonstration (`examples/receipt-queue.md`, `examples/updated.json`), synthetic evaluation cases (`examples/evaluation.md`), pytest suite (`tests/`), GitHub Actions CI workflow (`.github/workflows/ci.yml`), `pyproject.toml`, `uv.lock`, and MIT `LICENSE`.

[Unreleased]: https://github.com/aryandas079/assumption-hunter/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/aryandas079/assumption-hunter/releases/tag/v0.1.0
