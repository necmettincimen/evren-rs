# EVREN Developer Tooling — Technical Overview

*Necmettin Çimen · December 2026*

EVREN is a Turkish-first AI coding assistant. This document covers the open-source developer tooling I built around it: a command-line agent (first in Python, then rewritten in Rust), a VS Code extension, and a role-based SDLC orchestrator. The tools are clients of the EVREN LLM API (`https://evren-llmapi.ssyz.org.tr/v1`) and also work with any OpenAI-compatible endpoint. Project home: <https://evren.ssyz.org.tr>.

## 1. Repositories at a glance

| Repository | Language | Size | Status |
|---|---|---|---|
| [evren-rs](https://github.com/necmettincimen/evren-rs) | Rust | ~47k lines, ~389 tests, 6 crates | Active, v4.5.0 |
| [evren-vscode](https://github.com/necmettincimen/evren-vscode) | TypeScript | ~4.1k lines | v0.3.0 |
| [evren-cli](https://github.com/necmettincimen/evren-cli) | Python | ~36.6k lines, 526 tests | Archived at 3.11.0 |
| evren-sdlc / evren-sdlc-rs | Python / Rust | ~4.1k / ~5.7k lines | Private |

Timeline: the Python CLI was written between October 8 and November 2, 2026 (170 commits). The Rust rewrite started on November 1 and reached 4.5.0 on November 6, 2026 (63 commits).

## 2. Architecture

```
┌──────────────┐   NDJSON (stdio v1)   ┌─────────────────────────┐   HTTPS   ┌──────────────┐
│ VS Code ext. │ ◄───────────────────► │  evren  (Rust binary)   │ ────────► │  EVREN LLM   │
│ SDLC orch.   │   stdin / stdout      │  agent loop + tools     │           │  or OpenAI-  │
│ any client   │   stderr = logs       │  approvals, budgets     │           │  compatible  │
└──────────────┘                       └─────────────────────────┘           └──────────────┘
```

The CLI is the only component that talks to the model and holds API keys. Every other client (the editor extension, the orchestrator, scripts) drives it through one documented protocol. That keeps security decisions and secrets in one place.

The CLI runs in three modes:
- interactive REPL / TUI,
- headless single prompt (`-p`), for scripts and CI,
- `--stdio`, a machine protocol for other programs.

### Rust crate layout

| Crate | Responsibility | Lines |
|---|---|---|
| `evren-cli` | Binary entry point and modes (`--stdio`, `-p`, REPL) | — |
| `evren-agent` | Agent loop, tool gates, repeat breaker, context compaction, tracing | ~10.8k |
| `evren-core` | Config, settings, model registry, secret vault, tool implementations | ~17.9k |
| `evren-api` | LLM client (streaming, OpenAI-compatible) | ~2.5k |
| `evren-tui` | Terminal UI | ~8.0k |
| `evren-protocol` | Typed messages of the stdio v1 protocol | ~0.4k |

The protocol types live in their own small crate so clients and the core share one definition, with no dependency on the agent.

## 3. The stdio v1 protocol

Newline-delimited JSON on stdin/stdout; stderr carries logs only. Every message has an envelope with `v`, `type`, `id`, and `reply_to`.

- **Commands (client → CLI):** `prompt`, `cancel`, `approval_response` (allow / deny / always, optionally with `edited_content`), `ask_user_response`, `set_model`, `set_mode`, `list_sessions`, `resume`, `new_session`, `list_models`, `quota`, `slash`.
- **Events (CLI → client):** `ready`, `turn_start`, `assistant_delta`, `reasoning_delta`, `file_change_proposed`, `tool_result`, `turn_end`, and others.

The contract is published as a JSON Schema (2020-12) at `protocol/stdio-v1.schema.json`, so clients in any language can validate against it.

`approval_response` carrying `edited_content` is what lets the VS Code extension show a proposed change as a diff, let the user edit the right-hand side, and send the edited version back as the approved one.

## 4. Agent and tools

Tools available to the agent include `view_file`, `apply_patch`, `run_command` / `bash` / `powershell`, `ssh_run`, `ssh_write_file`, `web_fetch`, `todo_write`, `memory_save`, `ask_user`, and `clone_tree`.

The agent can work in roles: **analyst**, **developer**, **tester**, **shipper**. Plan agents split work into steps and run them in parallel in separate git worktrees, so parallel steps do not overwrite each other's files. Since 4.4.0, a plan step can also use a skill.

## 5. Safety model

An agent that edits files and runs commands needs guard rails that do not depend on the model behaving well:

- **Diff approval:** file changes are proposed first and applied only after the user approves them; the user can edit the change before approving.
- **Permission rules:** allow / deny / always-allow per tool and pattern.
- **Step and token budgets:** a turn cannot run forever or spend without limit.
- **Repeat breaker:** detects when the agent keeps calling the same tool with the same input and stops the loop.
- **Context compaction:** long sessions are summarised instead of silently losing earlier context.
- **Secret vault:** API keys and credentials are stored by the CLI and never passed to clients such as the editor extension.

## 6. VS Code extension

[evren-vscode](https://github.com/necmettincimen/evren-vscode) is a thin client over `evren --stdio`:

- sidebar chat (webview),
- diff approval using the native `vscode.diff` view with an editable right side,
- tabs: up to six parallel CLI sessions,
- session history and resume,
- an Agents panel,
- `@` mentions to attach files.

API keys stay in the CLI; the extension never sees them.

## 7. SDLC orchestrator

The orchestrator applies the agent to a whole ticket lifecycle. Each role runs as its own `evren --stdio` subprocess. A ticket moves through:

```
backlog → analyzing → ready → developing → testing → shipping → done
                ↘ needs_info        ↘ failed     (blocked after 3 rounds)
```

Each ticket gets its own git worktree. A human approves at the shipping gate; nothing ships automatically. Commands: `init`, `add`, `plan`, `run`, `board`, `show`, `watch`, `approve`, `reject`, `retry`, `archive`, `stats`. It exists in Python and Rust versions; both are private for now.

## 8. Testing without an LLM

Tests must not depend on a paid, non-deterministic model:

- **Fake model server:** the Python CLI's tests start a fake OpenAI-compatible server and drive the real `--stdio` process against it, on both Ubuntu and Windows CI.
- **Compatibility oracle:** the Rust rewrite is checked against the Python CLI. The compatibility suite (18/18 passing) uses Python 3.12 as the reference implementation.
- **Schema validation:** protocol messages are validated against the published JSON Schema.
- **Static analysis:** the Python repo ran CI, CodeQL, SonarCloud, and OpenSSF Scorecard workflows.

## 9. Python to Rust

The Python CLI proved the design: protocol, tools, safety model, and tests. Once it was stable, I froze it at 3.11.0 and rewrote it in Rust. The goals were:

- one static binary with no runtime to install,
- the same `.evren` file formats and the same stdio protocol, so existing clients keep working,
- behaviour checked against the Python version instead of re-specified from scratch.

Because the protocol was already fixed and covered by tests, the VS Code extension did not have to change when the backend language changed.

## 10. Links

- Rust CLI: <https://github.com/necmettincimen/evren-rs>
- VS Code extension: <https://github.com/necmettincimen/evren-vscode>
- Python CLI (archived): <https://github.com/necmettincimen/evren-cli>
- EVREN: <https://evren.ssyz.org.tr>

All public repositories are MIT licensed.
