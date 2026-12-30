# monavi Troubleshooting (v2.0)

- `AUTH_REQUIRED` / `AGENT_REVOKED`: ask the user to run `monavi setup` in their terminal to pair with Chrome (or `monavi setup --no-configure` to pair without updating local MCP client configs).
- `APPROVAL_PENDING`: ask the user to approve the popup in Chrome, then retry.
- `APPROVAL_DENIED`: stop and check with the user before starting a new session.
- `TASK_PAUSED`: keep the session; ask the user to click **Continue** in Chrome or **Resume** in the monavi popup, then run `monavi snapshot`.
- `DEVICE_OFFLINE`: ask the user to open Chrome and verify the monavi extension shows Connected.
- `PROTOCOL_VERSION_UNSUPPORTED` / `EXTENSION_UNSUPPORTED`: ask the user to run `monavi update` in their terminal to update the CLI and Chrome extension.
- Run `monavi doctor` or `monavi diagnose` for a live read-only check of relay latency, credentials, device online status, and extension version.
