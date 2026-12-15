---
name: lynko-review
description: >
  Review code changes, read diffs, and cross-reference across a codebase. Use
  when reviewing pull requests, auditing changes, comparing branches, or
  verifying code quality.
---

# Review with Lynko

> **Dispatch a reviewer.** Discover the Agent surface and eligible review role; use its live invocation help (e.g. `agent.invoke("claude", "reviewer", "Review this diff")`) to run an independent bounded review, then read findings with the returned Agent run handle. Optional `model` and `effort` depend on the installed profile; see the [DSL cheatsheet](../../reference/dsl-cheatsheet.md#invoking-agents). Dispatched reviewers may approve Tier 3 changes only after independent, evidence-based review at the required depth.

## Checking Current State

```
my-project.status()                          # Files with pending changes
my-project.diff()                            # Summary of all changes
my-project.log()                             # Recent commit history
my-project.log(max=20)                       # More history
my-project.log(commit="abc1234")             # Full message for a specific commit
```

## Reading Diffs

Collection-level diff gives an overview. File-level diff gives full hunks:

```
my-project.diff()                            # File names and line counts
my-project[src/server.go].diff()          # Full content diff for one file
```

## Comparing and Merging Branches

```
my-project.compare(base=main)                # Stat summary vs main
my-project.compare(base=main, mode=patch)    # Full patch vs main
my-project.merge("main")                     # Merge main into current branch
```

`merge()` creates drafts for all affected files. Conflicts have `<<<<<<` markers — resolve with `draft.edit()`, then `commit()`.

## Understanding Changed Code

When reviewing a change, read the surrounding context:

```
my-project[src/server.go].outline()        # See the full structure
my-project[src/server.go].expand("Handler") # Read the changed function
my-project[src/server.go].lines("35-55")   # Read around the change
```

## Tracing Impact

Check where changed symbols are used:

```
my-project.find_references("Handler")        # Who calls this?
my-project.find_definition("UserService")    # Where is this defined?
my-project[src/].grep("Handler", context_lines=2)  # All mentions in src/
```

## Review Checklist

1. `status()` — what files changed?
2. `diff()` — scan the overall shape of changes
3. **Architecture sanity / degrowth pass** — trace live callers before hardening abstractions
4. **Classify risk tier** (see below) — path and content signals decide depth
5. Review each file to tier-appropriate depth
6. Report findings grouped by tier; require evidence-backed judgment for Tier 3

### Architecture sanity / degrowth pass

For every meaningful changed surface, identify its production callers and adjacent wrappers before judging the patch locally.

- Zero production callers → first evaluate deletion.
- One specialized caller → first evaluate narrowing to that caller's real contract.
- Prefer **deletion → narrowing → reuse → new abstraction** unless concrete callers require broader machinery.
- If a fix adds validators, adapters, outcome types, helper layers, or tests, ask whether removing an obsolete capability makes that machinery unnecessary.
- After narrowing a contract, trace upward and downward until every layer advertises the same semantic boundary.
- "No callers", "all writers", "complete list", and similar absence/completeness statements are claims: verify with both reference tracing and a broad textual sweep.

### Mandatory simplicity rejection gate

**Reject verified over-defensive code, over-engineering, and unnecessary complexity.** These are blocking quality defects even when CI is green and the implementation follows an approved plan. The required standard is **simple, robust, elegant, efficient** code. A proposed new check/gate/review layer needs a demonstrated reachable failure or high-value contract gap not already enforced; do not manufacture blockers from hypotheticals.

Check for speculative compatibility/fallbacks, duplicate validators or state owners, unused/generalized abstractions, extra adapters/configuration/state, excessive retry/recovery branches, redundant fixture/test infrastructure, and defensive handling of states the production contract makes unreachable. Compare against the **smallest implementation preserving the same real requirements, security guarantees, and observable behavior**.

For each confirmed instance, identify the exact mechanism and caller path, explain its concrete maintenance/runtime cost, and name the simpler replacement or deletion. Verdict: **REQUEST CHANGES** (or scoped in-scope rejection), never APPROVE/APPROVE WITH NITS while it remains. Do not manufacture complexity findings from aesthetic preference or a hypothetical alternative without tracing the contract. Necessary authorization, validation, resource bounds, preservation, concurrency safety, and mandated test gates are not over-defense; review their implementation for proportionality rather than deleting the guarantee. The reviewer must not propose new layers, broad tests, or speculative guards as its own fix.

## Risk Tiers

Review is not uniform. Mechanical violations route back to the agent loop cheaply; judgment-heavy changes require independent technical review with evidence. Classify before reviewing.

### Tier 3 — Independent critical review required

Detect by path or content signal:

- **Database migrations:** `migrations/`, `schema/`, `*.sql`; diffs containing `ALTER TABLE`, `DROP`, `CREATE INDEX`
- **Auth / permissions:** `auth/`, `permissions/`, `iam/`, auth-layer middleware, changes to `@requires_*` decorators or equivalent
- **External contracts:** public API routes, SDK / proto files, OpenAPI / GraphQL schemas
- **Dependencies:** `package.json`, `go.mod`, `requirements.txt`, `Cargo.toml`, `pyproject.toml` — any added or upgraded third-party package
- **Security-sensitive:** encryption, key / secret handling, session management, CSRF / CORS config
- **Production reliability:** retry / timeout / circuit-breaker logic, rate limits, resource limits, feature flags gating production behavior
- **Infrastructure and CI:** `*.tf`, Kubernetes manifests, `.github/workflows/`, deploy configs

For Tier 3:

- Required symbol-first flow before broad grep on the risky path: `outline()` only the changed or conflict-relevant file(s), `expand()` each changed production symbol involved, `find_references()` for changed signatures or behavior-affecting symbols, then `grep()` for legacy patterns and uncaught dynamic usage.
- Example: `my-project[src/server.go].outline()` → `my-project[src/server.go].expand("Handler")` → `my-project.find_references("Handler")` → `my-project[src/].grep("legacyHandler", context_lines=2)`. Do not outline unrelated changed files unless the trace leads there.
- Identify the real risk, governing contract, counterexamples and applicable evidence. Perform independent critical review (obtain one if you authored the change) and resolve blocking findings before technical approval; do not substitute CI success or mechanical checks for judgment.
- Report APPROVE / REQUEST CHANGES / BLOCKED with evidence and scope. This skill adds no human sign-off step; follow any approval process the repository's owner has set. Technical approval is not authority to perform operations outside the assigned task.

### Tier 2 — Standard review

Default for most feature work, bug fixes, and refactors that don't touch Tier 3 surfaces.

- `outline()` + file-level `diff()` per changed file
- `expand()` on changed functions
- `find_references()` on changed signatures
- `grep()` for consistency with established patterns (error handling, naming, logging)

### Tier 1 — Light review

Low-blast-radius mechanical changes:

- Whitespace / formatting-only diffs
- Comment-only changes
- Test-file-only additions (new tests, no production code changes)
- Documentation (`*.md`, `docs/`)

`status()` + `diff()` sufficient. Skip the full checklist unless the diff reveals surprises.

### Consequential decisions and mission boundaries

Reviewers challenge consequential technical choices with evidence and alternatives; the agent responsible for the assigned work resolves in-scope design, contracts, initial criteria and sequencing through independent review and records the decision. A reviewer assigned read-only work does not modify or publish the reviewed source. Do not expand the assigned outcome, waive required evidence, exceed binding budgets, falsely close obligations, weaken security/preservation, or perform excluded operations. Report actual unresolved technical/permission constraints; continue independent work. Do not add approval checkpoints beyond the repository's governing policy.

### Classification caveat — path beats content

If a change appears mechanical but touches a Tier 3 path (a "formatting" change in `auth/middleware.go`, a "comment update" in a migration file), treat as Tier 3. **Path signal overrides content signal.** Agents reviewing their own previous edits are the most vulnerable to this — a change that looks cosmetic on diff may have non-cosmetic effect in a security-sensitive path. When in doubt, review at the higher-risk tier.