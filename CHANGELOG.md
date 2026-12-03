# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/); versions follow SemVer.

## [Unreleased]

### Fixed
- TUI graph view: scroll offset is clamped (no dead `k` presses after scrolling past the end); enter is ignored in the graph view and on an empty list; graph lines are cached until `t`/`r`/`s` instead of rebuilt on every key.
- `graph --infer-names`: projects with no commits no longer count as package publishers, so an uncommitted scaffold (e.g. `uv init rich`) stops attracting edges meant for the registry package.

## [v0.2.0] - 2026-11-18

### Added
- `graph --infer-names` (also with `--tui`): opt-in display-only edges from package-name matches in manifests (unique owners only).
- `coordinator graph --markdown` (Markdown report with Mermaid diagram) and `--tui` / `--tui --once` (TUI graph view); `g` toggles the graph in the TUI.
- `graph` lists projects with no dependencies and infers display-only edges from local-path dependencies in `pyproject.toml`, `Cargo.toml`, `package.json` and `go.mod` (`~>` in text, dashed in Mermaid); `--json` adds `inferred` and `isolated`.
- `scripts/install.sh`: user-level install via uv or pipx (`--copy`, `--uninstall`).

## [v0.1.0] - 2026-11-08

### Added
- Initial release: cross-repo status tracker with CLI and curses TUI.
- Adapters for GSD, spec-kit, OpenSpec, Superpowers, Kiro, BMAD and generic checkpoint files.
- Incremental scan, tracked set, local status git repo, dependency rollup, gaps/brief/note workflow for agents.
- Documentation suite: purpose, architecture, running, how-to, seven-chapter user manual.
- `coordinator track auto --prune` to make the tracked set exactly the top-N H1 projects.

### Fixed
- Repos with no commits reported their branch as `No`; the real branch name is now shown.
- `track list` no longer relies on a special case in `main()`.
