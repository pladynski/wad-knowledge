# WeAreDevelopers 2026 — demo rules

## Best practices for AI-assisted development of distributed systems

These are **demonstration rules** for the talk **"Best practices for AI-assisted
development of distributed systems"** by **Przemysław Ładyński** (CEO / CTO @ Graftcode)
at **WeAreDevelopers 2026**.

## What this repo shows

The talk demonstrates how we can **transfer developers' knowledge, experience and
guidance to AI agents** and bake it into an **AI-dev workflow** — so agents realize a
system the way an experienced engineer would, instead of an internet-average guess.

The idea: agents work in the repository and we *coach* them through it.

- **rules** (`.cursor/rules/*`) — what is allowed; the strict MUST-FOLLOW / MUST-AVOID conditions.
- **specs** (`.cursor/specs/*`) — the system architecture, requirements and the expected way to implement them.
- **skills** — how to properly use frameworks, tools, libraries and techniques.

The AI runs the same play every time, so your tenth service looks exactly like your first.

## Contents

- [`.cursor/rules/agent-workflow.mdc`](.cursor/rules/agent-workflow.mdc) — high-level working principles for the agent.
- [`.cursor/specs/architecture.md`](.cursor/specs/architecture.md) — architecture (React.js/JS frontend, .NET Core 9.0 in Docker Compose, in-memory data).
- [`.cursor/specs/security.md`](.cursor/specs/security.md) — JWT authentication and token validation.
- [`.cursor/specs/code-style.md`](.cursor/specs/code-style.md) — full, non-minified .NET code style.

## Speaker

**Przemysław Ładyński** — CEO / CTO @ Graftcode
[graftcode.com](https://graftcode.com) · [github.com/grft-dev](https://github.com/grft-dev)

> These rules are intentionally simple and demo-oriented; they exist to illustrate the
> practices from the talk, not to serve as a production-grade rule set.
