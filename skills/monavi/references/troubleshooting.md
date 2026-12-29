# monavi Troubleshooting (v2.0)

- `AUTH_REQUIRED` / `AGENT_REVOKED`: run `monavi setup <pairing-code>` to pair with Chrome.
- `APPROVAL_PENDING`: ask the user to approve the popup in Chrome, then retry.
- `APPROVAL_DENIED`: stop and check with the user before starting a new session.
- `TASK_PAUSED`: keep the session; ask the user to click **Continue** in Chrome or **Resume** in the monavi popup, then run `monavi snapshot`.
- `DEVICE_OFFLINE`: ask the user to open Chrome and verify the monavi extension shows Connected.
- `PROTOCOL_VERSION_UNSUPPORTED` / `EXTENSION_UNSUPPORTED`: run `monavi update` to update the CLI, refresh the global `monavi` skill, and download `monavi-latest.zip` to drag onto `chrome://extensions` (Developer mode) when the extension is behind.
- Run `monavi doctor` or `monavi diagnose` for a live check of relay latency, credentials, device online status, and extension version.
- Run `monavi update` to update the CLI, refresh the global `monavi` skill, and get extension ZIP update instructions (drag the downloaded `monavi-latest.zip` onto `chrome://extensions` with Developer mode enabled).
