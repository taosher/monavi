# monavi Command Reference (v2.0)

All browser tools are identical across the CLI (`monavi <tool>`), local stdio MCP (`monavi mcp`), and remote cloud MCP (`https://mcp.monavi.app/mcp`).

- `monavi navigate [--new-tab] <url>` — open URL in the active tab (pass `--new-tab` for a new tab, or reuse a named tab with `--id <name>`).
- `monavi back` / `monavi forward` — step through the active tab's browser history (validated against the `http(s)` allowlist).
- `monavi snapshot [--interactive-only] [--full] [--selector <css>] [--max-nodes <n>]` — compact semantic tree of the current viewport with scroll progress, fold counts, and short refs (`e1`, `e2`...); pass `--full` for the entire page.
- `monavi click <eN|css> [--force] [--wait-ms <n>]` — click element with wheel reveal-before-action, obscuration detection, and light link navigation settle.
- `monavi fill <eN|css> <value>` — focus, clear, and fill input (password/OTP masked in output).
- `monavi type <text> [--ref eN] [--delay <ms>]` — incremental typing.
- `monavi press <key>` — press key or combo (`Enter`, `Escape`, `Tab`, `Control+a`).
- `monavi select <eN|css> <value>` — select `<select>` option by value or label.
- `monavi hover <eN|css>` / `monavi drag <from> <to>` / `monavi scroll [up|down|left|right] [--amount <px>] [--ref <eN>]`
- `monavi wait_for [--text <t>] [--selector <css>] [--url <u>] [--ms <n>]`
- `monavi dialog <accept|dismiss> [--prompt <text>]`
- `monavi upload <files...> [--selector <css>]`
- `monavi eval <expression> [--world isolated|main]`
- `monavi screenshot [--full-page] [--format webp|jpeg|png] [--out <file>]`
- `monavi network <start|read|stop>` / `monavi console <start|read|stop>`
- `monavi tabs <list|new|switch|close> [--id <name>] [--keep-open] [--all]`
- `monavi handoff "<message>"` — pause session for user action in Chrome.
- `monavi execute "<js>" [--file <path>]` — run JS inside QuickJS WASM sandbox.
- `monavi search bookmarks <query>` / `monavi search history <query> [--sort recent|frequent]`
- `monavi -v` / `monavi status` / `monavi diagnose` / `monavi doctor` / `monavi tools` — local version, connection status, and read-only diagnostics.

## User-run maintenance & diagnostic commands

These interactive commands are run directly by the user in their own terminal:

- `monavi setup [pairing-code] [--no-configure]` — interactive pairing with the Chrome extension (saves `0600` credentials to `~/.monavi/credentials.json`; pass `--no-configure` to pair without writing local MCP client config entries).
- `monavi update [--force] [--no-open] [--json]` — interactive command to check for and install CLI and Chrome extension updates.
- `monavi report [--json] [--upload]` — previews a local redacted diagnostic summary containing only CLI/engine/Node versions, OS/architecture, relay hostname, session count, and redacted error logs (no page contents, cookies, or credentials). Passing `--upload` submits that redacted summary to the user's configured relay (`/v1/reports`) when explicitly requested by the user.
