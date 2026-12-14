# monavi Trust Boundaries (v2.0)

- **Pairing is not authorization**: pairing creates an agent credential; each new session requires user approval in Chrome (`Allow once`, `Always allow`, or `Deny`).
- **Human-only resume**: agents can pause with `handoff` but can never resume. Only a trusted user click in Chrome resumes control.
- **No cookie extraction**: the extension blocks cookie export/modification and sensitive network header interception.
- **QuickJS WASM sandbox**: `execute` runs in an isolated QuickJS WASM VM with strict CPU, memory, and wall-clock limits and zero Node/fs/fetch access.
- **Automatic redaction**: password/OTP fills, network auth headers, logs, and diagnostic reports automatically redact secrets.
