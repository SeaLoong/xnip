# Native DSH filesystem provider

This optional package replaces DSH's filesystem provider. DSH continues to own
the `read`, `write` and `edit` tools, permission checks, observations, diff
presentation and approval events. The provider calls xnip's existing core through
the local `xnip native serve` JSON-lines process.

`xnip-cli` bundles this adapter. Install it and use its `xnip` launcher with
an initialized DSH profile and the intended DSH executable:

```sh
npm install --global xnip-cli@latest
xnip native install --host dsh \
  --profile /absolute/DSH_HOME/profiles/web \
  --dsh /absolute/path/to/dsh
```

The npm launcher selects this bundled adapter. Standalone/source builds select
the package directory with `--plugin DIRECTORY`; an explicit option takes
precedence over the npm selection.

Use `native install --compact-tools` to select
concise model schemas and successful mutation receipts while keeping official
tool execution, validation, approval and diff metadata. See the
[measured token report](../../docs/benchmarks/dsh-compact-results.md) for costs
and [compact tool setup](../../docs/native.md#compact-tools).
The lifecycle revalidates profile-owned installations after host upgrades before
verify or uninstall, preserving current user package fields and lockfiles.

Updating npm does not replace the profile's private bundle. To update or
reinstall it, update the CLI with `npm install --global xnip-cli@latest`, then
uninstall and verify restoration with the original profile and state. Back up
the state if needed, clean the retained installation data, and reinstall using
the same state directory. Keep `--compact-tools` when you want compact presentation.
Restart the DSH host for that profile before opening or resuming sessions.
Follow the [reinstallation commands](../../docs/native.md#update-or-reinstall-a-profile-bundle).
Cleanup removes xnip's installation backups and manifest; DSH sessions remain
intact. Do not edit retained manifests or hashes by hand.

Fresh installations stage the adapter in
`PROFILE/.xnip-native-package` and select the relative bundle
`./.xnip-native-package` in the profile manifest. Configuration binds it to the
current xnip executable's absolute path. The profile's user patch, dependency
contents, lockfile and existing `node_modules` root symlink stay intact.
Installation snapshots cover the manifest and private adapter directory.
Retained name-based installations keep their original restoration path.

Use the same host arguments with `native verify`, `native uninstall` and
`native verify --restored`; the [lifecycle guide](../../docs/native.md) covers
cleanup status and retained coordination locks. Existing host sessions pick up
provider changes after restarting.

The existing `xnip-cli/dsh` MCP integration remains available independently.
Enable this bundle when choosing the native provider; its bundle patch disables
`fs-sandbox` and the existing `xnip-mcp` bridge, then inserts exactly one
`xnip-native-fs` entry. Removing it restores the earlier bundle composition.

Recorded host-lifecycle evidence covers Linux with DSH 0.2.1 rc.1–rc.5,
0.2.2 rc.1/rc.3/rc.5 and 0.3.0 rc.1. Validation uses the real official Loader, tools, idle AgentLoop,
approval service, Session, sandbox and diff presentation, without model calls.
The lifecycle verifies provider bytes and these official host contracts.
Third-party plugins remain under the user's host configuration; xnip's lifecycle
does not load or validate them. Other host versions are checked for the required
filesystem APIs before installation.

macOS and Windows DSH host journeys await dedicated validation. The CLI and MCP
have their own cross-platform executable verification.

Host-normalized CRLF matching is translated to exact byte edits while preserving
untouched storage bytes, BOM and EOF. Mixed newline spellings in a global
replacement use a guarded whole-file write. The local protocol accepts operation
requests up to 32 MiB; small edits remain small requests even on larger files.

From a checkout with the official hosts prepared under
`target/native-hosts/dsh-0.2.1-rc.5`:

```sh
python3 tests/native_e2e.py --host dsh --version 0.2.1-rc.5
node tests/dsh_native_contract.mjs
node tests/dsh_native_bytes.mjs
node tests/dsh_host_governance.mjs
node tests/dsh_native_packaged.mjs
cargo test --locked --test dsh_native_lifecycle_contract -- --ignored --nocapture
```

Set `XNIP_DSH_NATIVE_HOST` to a separately prepared host directory for the
individual Node and Rust suites. The unified runner uses `--version` to select
DSH versions and `--hosts-dir` to select their prepared parent directory.
See [native integration documentation](../../docs/native.md)
for the installer state, restoration boundaries and remaining host coverage.
