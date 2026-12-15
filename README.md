---
title: Lynko
audience: users
last_validated: 2026-10-09
---

# Lynko

A Lynko pod is a shared environment for agents. It combines your existing content sources, attached capabilities, role-scoped access, and persistent working state so different agents can work against the same environment.

Content stays addressable through stable structural handles — a section, function, row, file, or run — so agents can revisit the same organizational objects across steps and sessions instead of rebuilding context from file dumps. On writable sources, authorized agents use the same environment to edit, test, and commit.

## Quick Start

1. **Sign up** at [auth.lynko.ai](https://auth.lynko.ai/v1/ui/auth/signup) (invite required during [early access](reference/early-access.md)).
2. **Connect your AI client** using the MCP URL shown in Dashboard (the generic public URL is `https://mcp.lynko.ai/mcp`).
3. **Describe your project.** Where Manager access is enabled, review the offered authority and authorize a Manager, then ask your agent to assemble, verify and use a pod. Otherwise create or select a pod and add its sources in Dashboard.

See [Getting Started](getting-started.md) for the agent-first early-access path and manual alternative. Availability depends on your account, connection and current permissions.

## What Makes It Different

Four things, in the order you'll meet them.

**1. One shared environment.** A pod brings collections, attached nodes, scoped roles, and persistent working state together for one piece of work. Different agents can connect to the same pod without reconstructing that environment from scratch.

**2. Stable structural handles.** Content-intelligent navigation — structure-aware operations that match how content is naturally organized.

Code: understand structure without reading entire files.

```
my-project[src/server.go].outline()          # Types, functions, signatures
my-project[src/server.go].expand("Handler")  # One function's full body
my-project.find_definition("UserService")    # Jump to definition
my-project.find_references("UserService")    # Trace all usages
```

Docs, PDFs, and spreadsheets: navigate by structure, not by scrolling.

```
my-project[docs/guide.md].toc()                          # Table of contents
my-project[docs/guide.md].section("Setup")               # Read one section

my-contracts[msa-2026.pdf].section("Indemnification")    # Jump to one clause in a PDF
my-finance[q1-forecast.gsheet].sheets()                  # List spreadsheet tabs
```

**3. Safe, scoped edits.** The same operation that reads content also defines the edit scope. Versioning and rollback come from git — mechanisms your team already trusts; Lynko adds the scoping, the draft workflow, and the audit trail on top.

```
my-project[src/server.go].expand("Handler").draft.edit("old", "new")   # Scoped to one function
my-project[docs/guide.md].section("Setup").draft.edit("old", "new")    # Scoped to one section
my-project.diff()                                                       # Review changes
```

**4. Act and verify.** Edit → test → commit, one grammar. A CI node runs tests against your drafts before anything lands; a runner node executes commands on your machines. Your collections are the nouns; every new node adds a verb to the same grammar.

```
my-project.test(targets="api")                  # CI runs against draft state
ci["run-20260605-..."].grep("FAIL")             # Inspect results — the run is a handle too
my-project.commit("fix: update handler and docs")  # Publish
my-project["docs/"].commit("docs: guide")       # ...or publish just one path
```

**Smart resolution for reads, exact selection for commits:** a read resolves the path for you — `my-project[handler.go].read()` finds `src/internal/handler.go` if unique, and `section("setup")` matches "Setup Guide". The draft family — `status`, `diff`, `restore` and `commit` — is exact instead: its bracket is a literal, case-sensitive path, so `my-project["docs/"].commit("docs: guide")` takes the rows the same bracket's `diff()` selects — those pending when it runs — and every other staged change stays staged. See [Path Resolution](reference/dsl-cheatsheet.md#path-resolution).

Filesystem operations (`ls`, `grep`, `find`) and scoped search (`my-project[src/].grep("pattern")`) work as you'd expect. See the [DSL cheatsheet](reference/dsl-cheatsheet.md) for the full reference.

**Compared to a native connector:** A native connector gives an agent access to one source. Lynko makes connected sources part of one shared working environment with stable structural handles, scoped roles, persistent draft/run state, and attached capabilities such as CI and Runner. Native source systems remain authoritative.

## What's in This Repo

This repo is designed to be your first Lynko collection. Ask an authorized Manager to import and attach `https://github.com/lynko-ai/lynko.git`, or add it manually in Dashboard. Once working in that pod, explore it through conversation:

```
lynko.ls()
lynko[getting-started.md].toc()
lynko[skills/explore/SKILL.md].read()
```

The guide you're reading becomes navigable through the tool it describes.

| Path | What's inside |
|------|---------------|
| [getting-started.md](getting-started.md) | Step-by-step onboarding guide |
| [skills/](skills/) | Agent skills for common workflows |
| [reference/](reference/) | DSL cheatsheet, FAQ, and dashboard guide |

## Skills

Lynko ships skills that follow the [Agent Skills](https://agentskills.io) open standard, the same format used by Claude Code, OpenAI Codex, GitHub Copilot, and Cursor.

| Skill | Use when... |
|-------|-------------|
| [manage](skills/manage/) | Creating and configuring pods through an authorized Manager connection |
| [explore](skills/explore/) | Browsing repos, reading docs, searching code |
| [develop](skills/develop/) | Full development workflow: read, edit, test, commit |
| [review](skills/review/) | Reviewing changes, reading diffs |
| [run](skills/run/) | Executing commands on a target machine (builds, smoke tests, scripts) |

See [skills/README.md](skills/README.md) for installation instructions.

## Issues & Feedback

We're in **[early access](reference/early-access.md)** — expect rough edges, and your feedback directly shapes the product. We respond to everything.

- **Invite request**: fill out the [early access form](https://forms.gle/g3uk9itQ6oWRaeA98)
- **Email**: [siyuan@lynko.ai](mailto:siyuan@lynko.ai) — for urgent issues or anything you'd rather not file publicly
- **GitHub Issues**: [open an issue](../../issues/new/choose) — for bugs and feature requests. Include your MCP client (Claude, ChatGPT, etc.) and the DSL command that failed, if applicable

## Status

🚧 **[Early Access](reference/early-access.md)** — Lynko is pre-launch. No SLA, but actively developed. The platform and DSL may evolve based on feedback.

## Privacy & Data Handling

Lynko's full privacy policy is at [auth.lynko.ai/v1/ui/auth/privacy](https://auth.lynko.ai/v1/ui/auth/privacy). A short summary lives at [reference/privacy.md](reference/privacy.md) — covers what we hold, what we don't train on, and how to delete your data.

## Links

- **Dashboard**: [auth.lynko.ai](https://auth.lynko.ai/v1/ui/dashboard)
- **MCP endpoint**: `https://mcp.lynko.ai/mcp`
- **Agent Skills standard**: [agentskills.io](https://agentskills.io)
