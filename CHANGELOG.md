# Changelog

User-visible changes are recorded here. Versions follow Semantic Versioning; compatibility changes during v0.x are called out explicitly.

## [Unreleased]

## [0.6.10] - 2026-12-14

- Support DSH 0.3.0-rc.1 profile overlays, session services and native tool registry. Remove DSH peer version gates from both native and MCP bundles.
- Update serde_json to 1.0.157 in the CLI and Goose benchmark adapter to address deserialization advisories.

## [0.6.9] - 2026-11-25

- Load compact filesystem tools from the running DSH installation so a fresh profile can create and resume sessions without manually installing `@deepseek-ai/dsh-tool-fs`.
- Keep compact preset references and profile-owned installation state portable when moving a DSH profile. Use `xnip native rebind` to recover the state binding for an already moved 0.6.8 installation before reinstalling its private adapter. See [Moving a DSH profile](docs/native.md#moving-a-dsh-profile).

## [0.6.8] - 2026-11-17

- Fix compact DSH sessions failing to start when a preset loaded `./compact-tools.mjs` relative to the host loader. Installed patches now use the final profile bundle's absolute file URL, including nested preset plugins.
- Cover compact tool loading through the official preset/session path instead of relying only on composed configuration and injected tool factories. Document reinstalling affected profile bundles while retaining their original installation snapshots and sessions.

## [0.6.7] - 2026-11-16

- Remove the third-party `dsh-rewind-plugin` runtime, frozen-host and test dependencies. DSH lifecycle verification always checks the official provider's byte edits, observations, sandbox, approvals and diff presentation; user plugins remain under the host's management.
- Compare real tool and prompt contracts during recovery and verification while keeping third-party profile metadata outside those equality checks. Preserve retained installation manifests and use the validated host baseline when recovering an interrupted upgrade.
- Package the official host-governance helper with npm and verify its installed module graph. Preserve historical validation and benchmark records with their original scope.

## [0.6.6] - 2026-11-16

- Upgrade rmcp/rmcp-macros to 3.9.0 for RUSTSEC-2026-0457, RUSTSEC-2026-0461 and RUSTSEC-2026-0462, and rustix to 1.1.6 for RUSTSEC-2026-0486. Retain the Rust 1.89 minimum and complete verification policy.

- Revalidate DSH profile-owned installations after host and dependency upgrades, preserving current user package fields, lockfiles and dependency links during removal. Verify installed adapter integrity before adopting a new baseline.
- Support the official single-call and batch tool executors; expand frozen host fixtures to all five 0.2.1 release candidates and 0.2.2 rc.1/rc.3 with real approval and rewind checks. Resolve temporary-directory aliases before host verification.
- Verify the executable bound to the installed profile, including retained 0.6.4 adapters, so a missing old binary is reported before adopting an upgraded baseline. Preserve focused testing with a custom prepared-host directory.
- Add opt-in `native install --compact-tools` with concise schemas and successful mutation receipts, retaining official execution, policy, UI metadata and tool names. Include the module in npm artifact inventory and build fingerprints, with reproducible token measurements.

## [0.6.5] - 2026-11-16 — unpublished

- Publication stopped at the dependency-policy gate. Changes are included in 0.6.6.

## [0.6.4] - 2026-11-06

- Include the complete DSH native provider in `xnip-cli`; the npm launcher selects its bundled adapter for `native install`, with `--plugin` available as an explicit override.
- Install DSH native providers as profile-local directory bundles, keeping shared `node_modules` trees untouched and supporting linked profile dependencies. Retain restoration support for earlier package-manager installations.
- Report empty native state and missing installation manifests with actionable diagnostics. Make cleanup repeatable and report the retained coordination lock while preserving concurrent-operation protection.
- Verify the installed npm artifact through the complete DSH install, tool verification, uninstall, byte-exact restoration and cleanup journey, including profiles with shared linked dependencies.
- Stabilize isolated Linux updater test starts when copied executables briefly remain busy, preserving all protocol and state assertions. Surface Rust test failure details in CI annotations.
- Resolve installed npm consumer paths before module-origin checks, covering Windows 8.3 temporary-directory aliases. Verify the real short-path scenario in regular npm contracts and expose npm acceptance failures as CI annotations.

## [0.6.3] - 2026-11-06 — unpublished

- Publication stopped at Windows candidate acceptance. The installed-module path correction and packaged DSH lifecycle changes are included in 0.6.4.

## [0.6.2] - 2026-11-06 — unpublished

- Publication stopped at the CI gate. The packaged DSH lifecycle corrections are included in 0.6.4.

## [0.6.1] - 2026-11-06

- Update Tokio to 1.53.3 to address RUSTSEC-2026-0386 before stable publication.

- Add a single integration catalog and support matrix for host backends, plugin tools, SDK toolsets and client MCP profiles; expose the same entries through `doctor --native`.
- Add four xnip tools through OpenCode's official plugin API and aider's IO backend for eight pinned Coder formats.
- Add DeepAgents backends, LangGraph tools and official PydanticAI, OpenAI Agents, AutoGen, smolagents, Google ADK and CrewAI MCP toolsets with isolated dependency environments.
- Add fourteen client MCP profiles and `xnip mcp --cwd` for an explicit project directory across GUI and CLI launchers.
- Share the standard-library Python native client across Python IO adapters; preserve benchmark snapshots in a historical evidence index.
- Add native SDK adapters for Gemini's local filesystem service, Cline's `apply_patch` executor and OpenHands' `file_editor` IO, with the host's public tool definitions and governance.
- Extend real-tool E2E and local package loading to these SDK integrations; document setup, execution scope and restoration.
- Add Pi 1.3.0 native `read`/`edit`/`write` overrides through its official tool factories, preserving hooks, matching, rendering and extension reload behavior.
- Add negotiated UTF-8 native transport alongside byte arrays, with exact binary fallback and shared client packaging across JavaScript host adapters.
- Expand benchmarks across host providers, OpenCode plugins, aider formats, Python frameworks and MCP SDK/client routes; retain earlier provider and encoding snapshots in the historical index. Wire frozen setup and real-tool E2E into CI.
- Add a local DSH filesystem-provider integration that preserves native tool names, observation guards, approvals, diff presentation and compatible rewind behavior. Exercise official DSH `0.2.1-rc.2` and `0.2.1-rc.5`.
- Add explicit native install, verify, uninstall, recover, doctor and cleanup commands with profile snapshots and restoration checks.
- Expose nonwriting batch preparation and controlled commit through the existing core transaction API; native adapters use the same byte operations and recovery engine.
- Verify the existing DSH MCP bridge on rc.5 and declare both tested peer versions, supporting profile-scoped native/MCP selection.

## [0.5.7] - 2026-10-22

User-focused documentation and stricter, retry-safe release publication.

- Refresh both READMEs with status badges, standalone installation, practical editing and MCP examples, and a concise benchmark summary. Keep npm as an alternative and remove fixed release references and development details from the user entry points.
- Align the stable publishing workflow filename with the configured `publish.yml` trusted publisher.
- Isolate npm Trusted Publishing from project, user and environment credentials so failed OIDC authentication cannot fall back to a publishing token. Require signed provenance for each OIDC publication.
- Retry bounded reads when a newly created GitHub release draft is temporarily invisible, without creating a second draft or relaxing release identity and asset checks.

## [0.5.5] - 2026-10-22

DSH, Pi and Goose integrations, expanded native-editor benchmarks, and npm distribution of the same Rust CLI/MCP executable.

- Add DSH bundle/MCP, Pi session extension and Goose stdio configurations, with explicit cwd, lifecycle and local-package setup.
- Extend horizontal native-editor benchmarks with pinned official DSH, Pi and Goose executors, guarded and whole-write strategies, observable read prerequisites, byte-level checks and separate host MCP accounting.
- Upgrade the MCP SDK for Goose's default modern discovery negotiation while retaining legacy initialization; test both protocol lifecycles, error recovery and clean EOF shutdown.
- Distribute the `xnip` executable through the `xnip-cli` npm parent and six `xnip-*` platform packages, with `xnip-cli/native`, `xnip-cli/dsh` and `xnip-cli/pi` entries. Verify native payload hashes, embedded build identities, immutable execution caches and offline local tarballs. Keep local preparation private and require an explicit, complete public release.
- Cover real harness registration/disposal, editing semantics, package integrity, concurrent first launch, active-session package removal and abrupt wrapper shutdown. Add scoped CI checks and refresh integration, benchmark and packaging documentation.
- Handle delayed npm registry visibility by submitting native packages as a batch and verifying every platform before publishing the parent. Report definite npm rejections with credential-free error categories after one exact-version check; retain bounded verification for uncertain network results.
- Build and validate npm tarballs from the same six-platform release artifacts in CI, publish platform packages before the parent with explicit stable/development channels, verify registry integrity, and preserve resumable release behavior.
- Update `rustls-webpki` to 0.103.16 and `webpki-roots` to 1.0.10 to address RUSTSEC-2026-0382 and RUSTSEC-2026-0381; retain the bundled certificate data license notice.
- Disable dev-profile debug symbols in CI while retaining assertions and payload-size checks; locate the bundled npm CLI through both Windows and POSIX installation layouts.

## [0.4.0] - 2026-10-19

Smaller edit representations, reusable batch buffers and concise MCP receipts. Whole-file writes, literal insertion and compact file groups share the same validation and recovery path.

- Add explicit byte-preserving whole-file writes with optional complete-content guards, plus insertion beside a unique literal anchor.
- Accept compact file-group batches in MCP and CLI: share paths across ordered exact pairs or whole-file writes, reject aliases and validate all groups before committing. Use shared Windows Unicode path identities for alias checks and transaction lookup.
- Support multiline quoted native payloads and guarded `write` instructions without nested JSON escaping.
- Reduce line replacement to byte-span copies, assemble independent line batches once and share transaction snapshots. Ordered unique exact edits reuse copy-on-write buffers after validating each guard; identical edits avoid result allocation.
- Keep normal MCP batch and global-edit receipts to `written`; retain paths, match counts and execution modes in structured results. Add opt-in `mcp --receipts text` to omit structured results and their output schemas for agent clients, without constructing discarded metadata. Omit optional success flags and redundant false-default schema annotations.
- Preserve detailed MCP parameter error causes, move owned manifest strings without cloning, and detect inline JSON without duplicate native parsing.
- Add scoped CI verification, six-platform release builds and automatic development prereleases; stable tags reuse full verification for the exact release commit.
- Refresh CLI/MCP, integration, architecture, update and benchmark documentation and packaged agent references.
- Expand horizontal native benchmarks with relative paths, guarded and snapshot strategies, tighter native encodings, separate transport costs and byte-exact per-task frontiers.

## [0.3.1] - 2026-10-18

Smaller edit inputs and responses, byte-preserving operations, and silent background updates. The README now includes reproducible native-editor benchmark conclusions and an overview chart.

### Compatibility

- MCP advertises five tools by default: edit, apply, peek, find and recover. Use `xnip mcp --toolset full` to expose all ten tools.
- Reads default to 200 lines or 100 search hits and 12,000 payload bytes. Previews also default to 12,000 bytes; zero disables the corresponding cap. Truncation is explicit, including quiet mode.
- MCP rejects unknown arguments, including misspelled preview/check flags.
- `apply --check` no longer writes stdout `OK`. Use structured JSON receipts for scripts.
- Independent overlapping line edits are rejected; use `--sequential` for dependent operations.

### Editing and context

- Accept direct ordered `edits` arrays for MCP exact batches, without a nested manifest string.
- Reduce ordinary MCP write text to `written`; retain complete structured results and exceptional details. CLI defaults to one compact receipt, with JSON and expanded human output available.
- Share CLI/MCP read selection and budget behavior. Stream line selections and search hits without retaining a full line index or match list. Skip unused diffs during checks and non-preview renames.
- Fix empty-marker panics, context overflow, IO exit classification and missing retained rename journals.
- Provide concise Codex AGENTS instructions and an on-demand guide; synchronize the six editing references across integrations.

### Silent updates

- Add detached, nonblocking update checks with an OS-lock singleton per installation. Live MCP leases and a 30-minute CLI idle tail defer installation until the next eligible use; a prepared update has a 24-hour maximum deferral.
- Prefer GH-Proxy for public release metadata and assets; retry failed delivery directly against GitHub within one bounded HTTP budget. `XNIP_UPDATE_PROXY=direct` selects the official HTTPS route alone.
- Verify stable newer releases, archive checksums, paths and executable hashes. Existing mapped processes keep running across replacement. Windows state replacement supports concurrent readers without sleeps or retries.
- Keep checks, failures, fallback markers and retained backups in private state. No update notifications or text enter CLI/MCP responses.

### Evidence and distribution

- Execute native Codex, Gemini CLI, OpenCode and aider editing tools against xnip on 13 scenarios, with three repetitions, byte-level oracles, paired relative costs and reproducible charts. These measure editing executors, not full agent/model token usage.
- Rewrite behavior contracts around independent byte and sequence oracles, including lifecycle, recovery, budgets, transports and updater subprocesses.
- Automatically build six release targets after qualifying default-branch changes and successful CI. Verify all 21 assets in a draft before publishing; support safe reruns and protect existing tags/assets.
- A matching stable tag on the same commit suppresses a duplicate automatic prerelease. Stable releases include the matching changelog section in their release notes.

## [0.2.0] - 2026-10-16

- Add no-clobber whole-file rename to CLI/MCP edit, with same-filesystem identity preservation and explicit conflict checks.
- Import unified text diffs and apply_patch-style documents through `apply --format patch`; validate context, line counts, path boundaries and EOF markers.
- Add native/JSON/YAML create/delete/rename/edit batch operations and ordered virtual planning, with `--sequential` for dependent legacy operations.
- Route batch commits and renames through recovery snapshots, change detection and rollback attempts. Add `recover`/`xnip_recover` for explicit conflict-checked restoration; retain journals on failure.
- Add MCP apply previews/checks without stdout protocol pollution, and synchronize patch/recovery reference documents into installed skills.

- Add `edit` and `xnip_edit` as the primary editing entry point: create missing files without overwrite, replace exact blocks with unique-match guards, delete regular files, and preview/check across CLI and MCP. Preserve literal bytes and skip unchanged replacements.
- Rework the editing skill around replacing the default text editor while reusing known context; generate generic/GitHub/Claude variants and package their on-demand references. Document capability gaps and development/release differences.
- Preserve the preferred manifest parser's diagnostic on failed auto-detection instead of masking a JSON/YAML schema error with an unrelated fallback error.

- Fix `xnip_doctor` hanging in a persistent Windows MCP session by capturing terminal status before the protocol reader starts; add an end-to-end test that keeps stdin open across requests.

## [0.1.1] - 2026-10-15

First public release of xnip, a CLI and MCP stdio server for precise local text editing. The earlier v0.1.0 tag was an unpublished release candidate; no GitHub Release was published for it.

- Correct Git source installation to explicitly select the `xnip` package in this workspace.

### Features

- Nine commands: `peek`, `find`, `replace`, `insert`, `move`, `indent`, `apply`, `mcp` and `doctor`.
- Line ranges, regex line anchors, literal/regex boundary anchors and byte-pattern replacement with capture expansion.
- Native, JSON and YAML batch manifests; validation before writes, optional parallel preparation, per-file atomic replacement, previews and NDJSON execution events.
- Optional `<file>.bak` backups, expected-content checks for line replacement and constrained reverse operations.
- Eight MCP tools using the same editing core, with client configuration examples and explicit protocol/CLI differences.
- Linux musl, macOS and Windows release archives for x86_64 and ARM64; SHA256 sidecars; POSIX and PowerShell installers; six Agent integration packages.
- Generated generic/GitHub skill references, runnable tutorials, installation troubleshooting, contributor and release procedures.

### Correctness and safety

- Preserve existing file permissions and symbolic links; sync staged writes before replacement.
- Append `.bak` to the complete filename, avoiding collisions between files with different extensions. Reject batch targets that collide with backups.
- Group canonical target paths to avoid overwriting edits when one file has multiple path spellings.
- Resolve batch anchors against original content; reject mixed pattern/line edits and moves combined with other operations on the same file.
- Reject zero-match batch replacement, unknown JSON/YAML fields, invalid insertion positions, unsupported regex inversions and ignored pattern preconditions.
- Correct empty-file insertion, appending after an unterminated line, and move/revert round trips including adjacent no-ops.
- Keep `apply --json --check` valid NDJSON and reject combining JSON events with dry-run diffs.
- Preserve IO error exit codes, print help for an empty invocation and remove process-wide working-directory mutations from tests.
- Upgrade dependencies past the reviewed anyhow and crossbeam-epoch advisories; replace deprecated serde_yaml/unsafe-libyaml with serde-saphyr.

### Performance

- Stop retaining search hits at the requested cap and compute line offsets incrementally.
- Count matches during replacement instead of a separate full regex scan.
- Skip temporary writes for check/dry-run and bound parallel preparation by file count and available CPUs.
- Include Criterion benchmarks for range/pattern replacement, indentation, diff and limited/unlimited search.

### Requirements and limits

- Minimum Rust: **1.89**. Prebuilt binaries do not require Rust.
- Batch commits are atomic per file, not across the whole batch. A phase-2 failure reports already-committed paths and does not automatically roll back.
- `--was` compares the bytes read; it does not lock out concurrent writers. Replacement does not preserve hard-link identity, ownership, ACLs or extended attributes.
- `--revert` is not an undo log; information-losing transformations and ambiguous literal reversals require Git or backups for exact recovery.
- MCP write tools commit immediately; preview/check modes are available through the CLI. The server uses the launching user's filesystem permissions and is intended for trusted local clients.
- Native CLI arguments are literal shell arguments; no automatic `\n` decoding or newline-style conversion is performed.

[Unreleased]: https://github.com/SeaLoong/xnip/compare/v0.5.7...HEAD
[0.5.7]: https://github.com/SeaLoong/xnip/releases/tag/v0.5.7
[0.5.5]: https://github.com/SeaLoong/xnip/releases/tag/v0.5.5
[0.4.0]: https://github.com/SeaLoong/xnip/releases/tag/v0.4.0
[0.3.1]: https://github.com/SeaLoong/xnip/releases/tag/v0.3.1
[0.2.0]: https://github.com/SeaLoong/xnip/releases/tag/v0.2.0
[0.1.1]: https://github.com/SeaLoong/xnip/releases/tag/v0.1.1
