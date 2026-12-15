# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.3] - 2026-12-15

### Changed

- **Install instructions no longer pin stale versions.** The OpenCode setup
  commands in `docs/agent-plugin.md` pinned `@beremaran/godot-agent-loop@1.1.1`
  and now install unversioned, matching the README. The Codex marketplace
  snippet keeps its pinned ref because it asks for the signed public snapshot.
- **The engine-surface audit is regenerated.** It had failed every push since
  2026-08-04. `src/runtime-port.ts` and `src/project-config-file.ts` postdate
  the checked-in report, and one class moved from `reachable` to `tooled`
  because the shipped `plugin.gd` names it. The buckets move 81/859 to 82/858
  across 1036 classes; no class is added or removed.

There are no tool, schema, or runtime protocol changes; the server, the Godot
bridge add-on, and the agent adapters behave identically to `3.0.2`.

## [3.0.2] - 2026-12-15

### Security

- **The lint toolchain audits clean.** `markdownlint-cli2` moves from `0.23.1`
  to `0.24.2`, the first release carrying patched `markdown-it` and
  `smol-toml`, and the `js-yaml` override is refreshed to `5.6.0`.
- **`katex` is pinned to `0.18.2` through `overrides`.** `markdownlint` reaches
  KaTeX through `micromark-extension-math@3.1.0`, which still declares
  `katex ^0.16.0`, so no upstream upgrade reaches the patched release. The
  exposure is development-only; the published `files` whitelist never ships
  `markdownlint` or `katex`.
- **The evaluation harness lockfile is refreshed** after five months of drift,
  clearing 54 open advisories across `aiohttp`, `PyJWT`, `urllib3`,
  `soupsieve`, `certifi`, and `cryptography`. `mcp` moves to `1.30.0` and
  `inspect-ai` to `0.3.297`.
- **`s3fs` is constrained to `2026.6.0`.** `s3fs` and `inspect-ai` pin
  incompatible `fsspec` ranges, so a targeted upgrade silently retained the
  stale pin and left `PYSEC-2026-4217` (ReferenceFileSystem SSTI to RCE) open.

### Changed

- **Dependabot now watches `evals/inspect` weekly.** Its Python alerts had been
  accumulating without pull requests because only npm and `github-actions` were
  watched.
- **The `1.0.0` publication playbook records verified state** for each
  publication surface instead of asserting it.

There are no tool, schema, or runtime protocol changes; the server, the Godot
bridge add-on, and the agent adapters behave identically to `3.0.1`. Versions
`1.0.0` through `3.0.1` were published to npm and later unpublished, so npm
will not accept them again, and `3.0.2` is the first installable version.

## [3.0.1] - 2026-10-04

### Fixed

- **Server starts through npm bin symlinks.** `npx` and global installs launch
  `build/index.js` through a `node_modules/.bin` symlink, so the entry check
  never matched and the server exited silently. It now compares real paths.
- **Occupied runtime ports fail fast.** `run_project` checks the selected
  `GODOT_MCP_RUNTIME_PORT` before spawning Godot and watches startup for a bind
  failure, so it reports an ownership error instead of connecting to an
  unrelated process.

## [3.0.0] - 2026-08-04

### BREAKING

- **Advertised core tools removed.** The `core` surface drops from 19 to 16
  tools and the full catalog from 61 to 56. Clients must switch:
  `get_godot_version` and `get_project_info` → `run_project` metadata or
  `analyze_project_integrity`/host file reads; `validate_scripts` →
  `run_project_tests` with `scriptPaths`; `get_debug_output` →
  `game_get_logs`/`game_get_errors`; `export_project` →
  `verify_export_readiness`; signal introspection is now folded into
  `game_get_node_info` at `detail=full`; `launch_editor` → `editor_session`
  ensure; `validate_script` → `run_project_tests`.

### Removed

- **Six redundant tool identities.** `get_godot_version`, `get_project_info`,
  `validate_scripts`, `game_os_info`, `game_list_signals`, and `export_project`
  are removed from the catalog and return an unknown-tool error. Engine
  versions are reported by `run_project`; project metadata is read through
  `analyze_project_integrity` or host file reads; script validation goes through
  `run_project_tests`; runtime platform observation uses the remaining runtime
  reads; signal connections are folded into `game_get_node_info` at
  `detail=full`; and export work uses `verify_export_readiness`. The advertised
  `core` surface drops from 19 to 16 tools, and the full catalog from 61 to 56
  tools.
- **`editor_control` mutating actions.** `set_property` and `rename_node` are
  removed from `editor_control`; scene mutations go through
  `editor_transaction` so they remain one undo step. `editor_control` keeps
  inspect, select, save, reload, open_scene, undo, and redo.
- **Redundant editor and validation identities.** `launch_editor` is removed;
  `editor_session ensure` with `launchIfNeeded` covers attach-or-launch, and the
  transient-addon launch path is unchanged. `validate_script` is removed; pass
  `scriptPaths` to `run_project_tests`-style headless checks. Both return an
  unknown-tool error.
- **`get_debug_output`.** Superseded by the cursor reads `game_get_logs` and
  `game_get_errors`, which page the same captured process output with
  `remaining`/`byteLimited` bounds. The advertised `core` surface drops to 16
  tools; exact byte/token figures are in
  [`docs/coverage/tool-surface.json`](docs/coverage/tool-surface.json).
- **Dead headless-operation scaffolding.** `src/headless-operation-runner.ts`
  and `src/headless-operation-service.ts` (plus the `executeOperation` path and
  the `godot_operations.gd` script they drove) are deleted. Retained project
  tools never used the runner, and `src/headless-mode.ts` stays as the
  `run_project`/editor headless gating flag.

### New tool

- **`game_pause` hidden tool.** Sets or clears `SceneTree.paused` on the running
  game through the existing `pause` runtime command. It stays out of the core
  surface and is reachable through `godot_catalog` + `godot_call`.

## [2.0.0] - 2026-08-04

### BREAKING

- **Lean tool-surface reduction.** The catalog shrinks from 173 tools to 64:
  109 tools are removed (70 subsystem runtime wrappers, 38 project
  file/authoring/settings/CI tools, and the deprecated `godot_tools` alias).
  The advertised `core` surface is now 20 tools — `godot_catalog`,
  `godot_call`, `get_project_info`, `get_godot_version`, `run_project`,
  `stop_project`, `get_debug_output`, `editor_session`, `editor_transaction`,
  `game_screenshot`, `game_get_scene_tree`, `game_get_ui`, `game_get_node_info`,
  `game_get_errors`, `game_get_logs`, `game_scenario`, `game_wait_until`,
  `validate_scripts`, `run_project_tests`, and `verify_project` — at 32,787
  bytes / ~8,197 estimated tokens, a 92.39% reduction against the full 64-tool
  surface (430,774 bytes / ~107,694 estimated tokens). A tool earns its place
  only if it does something file editing plus shell cannot, and the product is
  the feedback loop: author files → validate → run → observe → interact →
  assert.
- Remove the `GODOT_MCP_AUTHORING_MODE` environment variable (host file tools
  and watched-mode `editor_transaction` replace the persistent authoring
  session) and the `benchmark:loop` npm script.
- Migration: author `.gd`/`.tscn`/`.tres`/`project.godot` with the coding
  agent's own file tools; use `editor_transaction` in watched mode; reach the
  44 hidden tools via `godot_catalog` + `godot_call`; opted-in agents use the
  privileged `reflection`/`code-execution` generics in place of the deleted
  subsystem runtime wrappers. Clients still calling `godot_tools` receive an
  unknown-tool error and must switch to `godot_catalog`/`godot_call`.

## [1.2.0] - 2026-08-03

### Editor

- Route project.godot mutations through the attached editor bridge while an
  editor session is connected: `modify_project_settings`, `set_main_scene`, and
  `manage_input_map` add/remove now apply through `ProjectSettings` inside the
  editor and persist with the editor's own save, so the editor never reports
  `project.godot` as modified on disk and no "reload from disk?" prompt appears
  while the agent works.
- Add the additive `project_settings` editor bridge command. The addon decodes
  each JSON entry, preserves the existing setting's Variant type, merges
  `InputEventKey` events into the in-memory input action with physical keycode
  deduplication, and erases settings with a null value. Editor protocol `2` is
  unchanged; addons that predate the command fall back to the declared
  file-backed implementation.

## [1.1.6] - 2026-08-02

### Authoring

- Spawn the persistent authoring session with Godot's `--headless` flag so MCP
  authoring no longer leaves a visible `<project> (DEBUG)` helper window open
  for the server's lifetime (#29). Authoring operations are pure
  scene/resource manipulation and never required a rendering context, so the
  session is now windowless by design.

### Input

- Map `game_mouse_move` relative deltas from the schema-declared
  `relative_x`/`relative_y` arguments instead of dropped camelCase names, so
  synthetic mouse motion delivers the caller's movement to the game.
- Flush synthetic mouse motion immediately while input accumulation is
  disabled, so a buffered OS event cannot merge with and transform the
  caller-supplied deltas.

### Developer Experience

- Make the pre-commit hook a fast gate (`npm run check:fast`: lint plus a
  no-emit TypeScript check) instead of the multi-minute `npm run check`, and
  keep the full gate for CI and release validation.
- Let `npm run coverage:engine -- --check` skip with a warning instead of
  failing when `GODOT_BIN` is unset, so environment absence no longer rejects
  commits or local checks.
- Reduce the automated suite from 1,041 runnable Vitest cases to 83 focused
  smoke cases: 60 unit/contract cases and 23 real-engine E2E cases. The retained
  paths cover server startup, registry/schema parity, authoring and editor
  connections, process ownership, adapters, and cross-platform execution.
- Remove the obsolete per-tool coverage inventory, direct Godot runners, and
  deterministic golden replay. `npm run check` now runs lint, one build, and the
  retained unit suite; release validation reuses its own build.

### E2E stability

- Stabilize Godot input and resource fixtures, share MCP servers across E2E
  cases, and measure per-server startup overhead.

## [1.1.5] - 2026-08-01

### Evaluations

- Add a layered MCP qualification framework covering protocol, tool, engine, and
  agent workflow evidence, with pinned Inspect AI tooling, deterministic
  scorers, and comparison reports.
- Add release and CI checks for evaluation corpus integrity, tool coverage,
  transport equivalence, and Godot compatibility.
- Keep paid behavioural evaluation as an explicit opt-in workflow rather than a
  requirement for npm publication.

### Reliability

- Retry editor pause-state checks so transient editor bridge disconnects do not
  spuriously refuse agent mutations.
- Retarget project symlinks before updating them to avoid escape races during
  macOS path canonicalization.

## [1.1.4] - 2026-07-26

### Validation and startup clarity

- Reject fatal Godot startup errors earlier during validation and clarify
  project validation and status messaging to reduce ambiguous failures.
- Bound game observations and enforce safe input handling, including held-input
  and unprivileged property waits.
- Prevent scene-root name collisions and tighten scenario argument validation.
- Keep output stable when runtime reflection is unavailable.
- Omit transient bridge files from project scans only when ownership is clear,
  so user files remain visible.
- Improve structured output compatibility and project setting handling.

## [1.1.3] - 2026-07-19

### Headless authoring and compatibility

- Add `GODOT_MCP_AUTHORING_MODE=headless` for scene and resource authoring
  without a persistent helper window; `persistent` remains the default.
- Add a scheduled compatibility check for new stable Godot 4 releases, with
  known-good comparison and issue reporting for confirmed regressions.

### Audit and policy fixes

- Exclude only byte-proven, MCP-owned transient bridge files from project
  integrity scans and whole-project script validation.
- Fail property waits and scenario property assertions at once when the runtime
  lacks reflection access, with clear opt-in and log or UI fallbacks.

## [1.1.2] - 2026-07-17

### Testing

- Increase the agent package layout test timeout so the release gate remains
  stable on slower verification environments.

## [1.1.1] - 2026-07-16

### Packaging

- Keep the generated Godot extension API audit cache outside the shipped
  `build/` tree so npm publication produces the same bounded package contents
  as the deterministic release candidate.

## [1.1.0] - 2026-07-16

### Editor-native workflow

- Add secure, persistent editor-native attachment with per-project discovery,
  acknowledged external synchronization, compound transactions, and trace
  replay.
- Add an idempotent `editor_session` lifecycle contract plus bounded waits,
  scenarios, and richer screenshot and performance evidence.

### Compatibility

- Raise the supported Godot compatibility floor to 4.7 across the editor addon,
  generated projects, .NET defaults, export generators, CI, and agent workflows.
- Require protocol 1 persistent editor addons to be replaced and Godot to be
  restarted; detached authoring and CI remain supported.

## [1.0.1] - 2026-07-15

### Fixed

- Canonicalize macOS project paths before listing files or validating scripts,
  including `/var` to `/private/var` aliases, while preventing symlink retarget
  races from escaping configured project roots.
- Make headed-editor process evidence and WebSocket fixture teardown portable
  across Linux, macOS, and Windows verification environments.
- Keep patch-level Godot engine audits reproducible when the complete generated
  API surface is identical to the checked-in baseline.

### Changed

- Run export inspection, classification, and path-security coverage on every
  supported host while retaining real Linux artifact execution in its dedicated
  export-template job.
- Refine product documentation, tool discovery guidance, and repository
  community-health files.

## [1.0.0] - 2026-07-14

First release under the independent `@beremaran/godot-agent-loop` product
identity. Full release notes: [`docs/releases/1.0.0.md`](docs/releases/1.0.0.md).

### Added

- MCP automation loop for Godot 4 with 167 tools exercised
  through the complete MCP-to-Godot path and 358 traced public actions.
- Compact 39-tool default surface (81.56% smaller by schema bytes) with the full
  catalog reachable through the `godot_tools` meta-tool.
- Persistent and transient editor bridges with an authenticated protocol and a
  human **Pause Agent** control; user-managed addons are never overwritten.
- Client-neutral `agent-plugin/` bundle carrying MCP configuration and canonical
  build/debug/verify/ship workflows for Claude Code, Codex, OpenCode, and Pi.
- C# / .NET project support, GDScript diagnostics, project testing,
  import/addon integrity checks, export readiness, and deterministic
  verification workflows.
- Deterministic golden-agent acceptance: a cold agent built and independently
  verified a playable win/lose game from an empty directory with zero human
  corrections.

### Security

- Reflection, code-execution, and networking privilege groups are denied by
  default and must be opted into explicitly.
- Runtime connections are authenticated with a per-session secret; transports
  bind to loopback and retained logs are bounded and redacted.

[3.0.3]: https://github.com/beremaran/godot-agent-loop/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/beremaran/godot-agent-loop/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/beremaran/godot-agent-loop/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/beremaran/godot-agent-loop/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.6...v2.0.0
[1.1.6]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/beremaran/godot-agent-loop/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/beremaran/godot-agent-loop/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/beremaran/godot-agent-loop/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/beremaran/godot-agent-loop/releases/tag/v1.0.0
