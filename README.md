<div align="center">

# 🎙️ Voice Command Hub

**Say it on your phone. A machine you own does it. Nothing listens on a port.**

A privacy-first remote operator: an Android app captures and transcribes voice (on-device, with a
self-hosted server fallback), turns it into a **typed, whitelisted command** — never raw shell — and
hands it to a self-hosted runner on your own PC through a manual-only workflow. You approve on the
phone; the machine executes; artifacts come back.

[![License: MIT](https://img.shields.io/badge/license-MIT-0b0b0b.svg)](LICENSE)
[![Android](https://img.shields.io/badge/android-Kotlin-3ddc84.svg)](https://developer.android.com)
[![Server](https://img.shields.io/badge/server-FastAPI%20STT-009688.svg)](https://fastapi.tiangolo.com)
[![Execution](https://img.shields.io/badge/execution-self--hosted%20runner-2088ff.svg)](https://docs.github.com/actions)
[![Inbound ports](https://img.shields.io/badge/inbound%20ports-0-2ea44f.svg)](#why-runners-instead-of-an-agent)
[![AI](https://img.shields.io/badge/voice%20%C2%B7%20intent-Grok-111111.svg)](https://x.ai)

</div>

> **Reference implementation with synthetic data.** The workflow, command schema and sample payloads
> are illustrative. No hostnames, tokens or personal paths are included; the example workflow is
> disabled by design until you point it at your own runner. The app and hub themselves are **Planned**
> — see [Implementation status](#implementation-status).

---

## Implementation status

`Implemented` — the artefact is in this repository and can be inspected here.
`Verified` — a check was actually run and its result is stated.
`Planned` — described here but **not** present in this repository.
Last checked: 2026-12-05.

| Area | Status | What is actually here / how it was checked |
|---|---|---|
| Action registry, spec-hash handshake, threat model | **Implemented · Verified** | `docs/architecture.md` — allowlist table with risk class per action; no free-form shell action |
| Manual-only execution workflow | **Implemented · Verified** | `docs/workflows/pc-commander.example.yml` — parses as YAML; example file, `workflow_dispatch` only, not enabled (it is kept outside `.github/workflows/` on purpose) |
| Typed command queue with three risk classes | **Implemented · Verified** | `examples/command-queue.example.json` — parses as JSON; 3 commands, one per risk class |
| Android app (Kotlin, STT, review sheet) | **Planned** | No Kotlin source, Gradle build or APK in this repository |
| FastAPI hub, audit store, artifact download | **Planned** | No `app/`, `requirements.txt` or `.env.example` here |
| Grok intent parsing (tool call into a closed schema) | **Planned** | Only the target action schema and synthetic commands exist; no xAI call or prompt is shipped |
| Grok Bot schedules, on-device STT | **Planned** | Described only |
| Grok Build as a development tool | **Not evidenced** | No prompts, contract tests or review trail here |

---

## Why runners instead of an agent

The usual remote-control design installs a daemon that listens on a port, and then spends the rest
of its life being protected by a firewall you hope is configured correctly. This does the opposite:

- **No inbound port.** The machine polls for work through a self-hosted GitHub Actions runner. A
  laptop behind carrier NAT works exactly like a server.
- **Manual trigger only.** The workflow is `workflow_dispatch`; there is no `pull_request` trigger,
  so a stranger's PR cannot execute code on your machine.
- **Typed commands.** The phone sends an *action object*, not a shell string. The runner renders it
  with a template from a fixed action registry.
- **Two approvals.** You approve on the phone; the runner re-checks the spec hash before executing.

---

## Architecture

```mermaid
flowchart LR
    subgraph Phone["Android app"]
        REC[Recorder<br/>16 kHz mono]
        STT[STT<br/>on-device or server]
        PARSE[Intent parser<br/>Grok tool call]
        REV[Review sheet<br/>action + params]
        REC --> STT --> PARSE --> REV
    end

    subgraph Hub["Command hub (server)"]
        API[FastAPI<br/>auth · queue]
        DB[(SQLite<br/>audit log)]
        SPEC[Spec builder<br/>action registry]
        API --- DB
        API --- SPEC
    end

    subgraph Runner["Your PC · self-hosted runner"]
        WF[workflow_dispatch<br/>pc-commander]
        EXE[Action executor<br/>template + allowlist]
        ART[Artifacts<br/>screenshot · log tail]
        WF --> EXE --> ART
    end

    REV -- approve --> API
    API -- dispatch(workflow, inputs) --> WF
    ART -- download --> API
    API --> Phone
```

### The path of one sentence

```
"capture the screen on the office machine"
  → transcript (ko/en/bn)            "사무실 컴퓨터 화면 캡처해줘"
  → intent + slots                   { action: "screen.capture", target: "office" }
  → action registry lookup           allowed? requires approval?
  → spec + hash                      sha256(action|params|nonce|issued_at)
  → phone review sheet               user taps Run
  → workflow_dispatch                inputs: spec (base64 json), hash
  → runner re-validates hash         mismatch ⇒ abort, audit row
  → execute from template            no free-form shell
  → artifact uploaded                JPEG, 7-day retention
```

---

## Features

| Area | Detail |
|---|---|
| Voice capture | Foreground service, 16 kHz mono, chunked upload with resume |
| Transcription | On-device model by default; server fallback (FastAPI + whisper-class model) when offline accuracy drops |
| Multilingual | Korean, English, Bengali — the parser keeps the detected language for the confirmation prompt |
| Intent parsing | Grok tool-calling into a **closed schema**; unknown actions are refused, not guessed |
| Action registry | `screen.capture`, `files.list`, `log.tail`, `script.run:<name>`, each with typed params and a template |
| Approval | Per-action risk class; `script.run` always requires an explicit tap, never voice-only |
| Execution | GitHub Actions self-hosted runner, `workflow_dispatch`, job timeout, artifact upload |
| Audit | append-only SQLite: transcript hash, action, params hash, actor, runner, result |
| Kill switch | disable the workflow, revoke the runner token, or rotate the hub key — any one stops execution |

---

## How Grok / xAI fits in

**Status:** in this repository Grok appears as a design decision. The intent parser and the scheduled
Bot jobs are **Planned**; no model call is implemented here (see
[Implementation status](#implementation-status)).

- **Speech → text worth acting on.** Grok handles the messy part: mixed-language sentences, product
  names and half-finished commands ("the, uh, the report from yesterday — no, the CSV one").
- **Tool calling instead of text generation.** The parser is given the action registry as tools and
  must return a valid call or nothing. This is the difference between a voice assistant and a remote
  code-execution vulnerability.
- **Disambiguation with read-only tools.** "The report from yesterday" first triggers `files.list`
  (read-only, no approval) and the candidate list is shown on the phone before any action runs.
- **Grok Bot for scheduled work.** Recurring jobs (morning screenshot, nightly log tail) are owned by
  a Grok Bot schedule, so the phone is not the only trigger.
- **Built with Grok Build (working method, not evidenced here).** The intent is that the Android
  action schema, the workflow and the spec-hash handshake are developed and reviewed with Grok Build.
  This repository carries the contracts only — no prompts, contract test run or review history.

---

## Quickstart — reference stack (not runnable from this repository)

> **What this is.** The steps show how the full pipeline is assembled. This repository ships the
> architecture note, one example workflow and one command queue; there is no `app/`, no
> `requirements.txt` and no `tools/simulate.py`, so the virtualenv step is where it stops.

```bash
git clone https://github.com/niceimp-D/voice-command-hub.git
cd voice-command-hub

# 1. Hub
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload          # http://localhost:8000/docs

# 2. Try the pipeline without a phone
python tools/simulate.py --text "capture the screen on the office machine"
# → prints transcript, parsed action, spec, hash, and the exact workflow inputs
#    (no workflow is dispatched without --dispatch)

# 3. Runner side — inspect, do not enable
cat docs/workflows/pc-commander.example.yml
```

Enabling the workflow for real requires your own runner and is deliberately a manual step. The
example lives in `docs/workflows/`, not in `.github/workflows/`, so nothing is registered when the
repository is cloned; copying it into `.github/workflows/` is the first half of enabling it.

1. Register a self-hosted runner on the target machine (labels `office` / `laptop`).
2. Copy `docs/workflows/pc-commander.example.yml` into `.github/workflows/pc-commander.yml`, set `TARGET_LABELS`.
3. Store the hub key as a repository secret; the workflow refuses to run without it.

---

## Repository layout

```
.
├── examples/
│   └── command-queue.example.json # three synthetic commands in different risk classes
├── docs/
│   ├── architecture.md           # action registry, spec hash, threat model
│   └── workflows/
│       └── pc-commander.example.yml  # manual-only workflow (not registered until moved to .github/workflows)
└── README.md
```

---

## A dispatched command, end to end

```json
{
  "id": "cmd_20261204_0007",
  "transcript": "capture the screen on the office machine",
  "action": "screen.capture",
  "params": { "target": "office", "format": "jpeg", "quality": 70 },
  "risk": "low",
  "requires_approval": true,
  "spec_hash": "9f2c1b…",
  "issued_at": "2026-12-04T09:31:02Z",
  "expires_at": "2026-12-04T09:36:02Z",
  "status": "approved"
}
```

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| App | Kotlin, Jetpack Compose, foreground service | Reliable capture, modern UI, small APK |
| STT | on-device model + FastAPI fallback | Works on a plane; accurate when online |
| Intent | Grok tool calling, closed schema | No free-form shell, ever |
| Hub | FastAPI + SQLite | One process, one file, easy audit |
| Execution | GitHub Actions self-hosted runner | Outbound-only, no open port |
| Artifacts | Actions artifacts (7 days) | Automatic retention, no storage to run |

---

## Honest limitations

- Screen capture fails on machines whose security software blocks `BitBlt`/`CopyFromScreen`. The hub
  reports `capture_unavailable` rather than trying to bypass a corporate DLP agent.
- A self-hosted runner is remote code execution by definition. Treat the repository as a trusted
  boundary: workflow changes need review, and the runner should live on a machine you would hand to
  your worst colleague.
- The parser is good, not clairvoyant. Anything below 0.7 confidence asks instead of guessing, which
  is slower and correct.
- On-device STT drains battery; the app prefers charging + Wi-Fi for long recordings.

## Roadmap

- [ ] On-device wake word with a hard 30-second command window
- [ ] Action registry signing (per-action signature, not just spec hash)
- [ ] Multi-device fan-out with per-device capability discovery

## License

MIT — see [LICENSE](LICENSE).
