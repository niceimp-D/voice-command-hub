# Architecture notes

## Action registry

The registry is the entire security model. An action exists only if it is declared here, with typed
parameters and a rendering template.

| Action | Params | Risk | Approval | Renders to |
|---|---|---|---|---|
| `system.disk_usage` | `target`, `paths[]` | none | no | `Get-PSDrive` |
| `screen.capture` | `target`, `format`, `quality` | low | yes | capture tool with fixed args |
| `files.list` | `target`, `glob`, `limit` | none | no | `Get-ChildItem -Filter <glob>` |
| `log.tail` | `target`, `path` (from allowlist), `lines` | low | yes | `Get-Content -Tail <n>` |
| `script.run` | `target`, `name` (from allowlist), `args[]` | high | yes, tap only | `pwsh -File scripts/<name>.ps1 <args>` |

Rules:

1. No action accepts a free-form command string. There is no `shell.exec`.
2. `args[]` are passed as an array to a script file; never interpolated into a command line.
3. `path` params are validated against a per-host allowlist of directories.
4. Unknown action or unknown param key ⇒ `400`, nothing is dispatched.

## Spec and hash

```
spec   = json({ action, params, nonce, issued_at, actor, target })
spec_hash = sha256(spec)          # first 16 hex chars carried in workflow input
```

The phone shows `action` and a human summary; the hash binds the approval to exactly that spec. The
runner recomputes it and aborts on mismatch. `expires_at` (5 minutes) limits replay.

## Why GitHub Actions as the transport

| Property | Consequence |
|---|---|
| Outbound polling only | No inbound port, no firewall exception, works behind NAT |
| `workflow_dispatch` only | No PR/push path to execution |
| Ephemeral runner temp | Artifacts are explicit, not ambient |
| Built-in audit | Every run has an actor, a timestamp and a log |
| Cost | Free minutes for a personal repo; no server to patch |

The trade-off is latency (dispatch to start is seconds, not milliseconds) and dependency on the
platform. For "capture my screen" and "tail this log", seconds are fine.

## Threat model

| Threat | Mitigation |
|---|---|
| Model invents a command | Closed schema + registry; unknown action refused |
| Stolen phone approves something | `script.run` needs device unlock + tap; audit shows actor and nonce |
| Replayed workflow run | `spec_hash` + `expires_at` + per-target concurrency |
| Malicious PR | No PR trigger; workflow file changes require repo write access |
| Leaked runner token | Registration tokens are 1-hour and never committed; revoke + re-register |
| Exfiltration through artifacts | Artifact names and paths are fixed; a `files.list` result is capped at 200 entries |

## Storage and retention

- Hub SQLite: transcripts are stored **hashed by default**; the raw text is optional and off by
  default. Audit rows keep action, params hash, actor, runner id, result code.
- Artifacts: 7 days on the Actions side, downloaded to the hub only when the phone asks for them.
- Logs: 30 days in the hub, then rolled into daily counts.
