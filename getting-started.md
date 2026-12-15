---
title: Getting Started with Lynko
audience: users
last_validated: 2026-11-25
---

# Getting Started with Lynko

A guide from zero to a useful shared environment, with an optional first edit on a writable source.

## Prerequisites

- An invite code (see [early access](reference/early-access.md) for how to get one)
- An MCP-compatible AI client (Claude, ChatGPT, or any client supporting custom MCP connectors)

## 1. Create Your Account

1. Go to [auth.lynko.ai/v1/ui/auth/signup](https://auth.lynko.ai/v1/ui/auth/signup)
2. Enter your invite code, email, and display name
3. Agree to the terms of service
4. Verify your email — you'll be redirected to the dashboard

## 2. Connect Your AI Client

Open Dashboard and use the displayed MCP connector URL. The generic public URL is `https://mcp.lynko.ai/mcp`.

Add it as a custom MCP connector in your client. Dynamic client registration normally needs only the URL, not a client ID or secret. Sign in and review the consent choices.

- **Manager:** if offered, select the Manager appropriate to your task. A new General Manager starts with Full management access; existing Managers may have narrower authority. Review the actual consent disclosure before approving. Full covers eligible current and future owned pods and sources, including private content reachable with saved credentials, and permits configuring and using approved execution resources (commands run as the machine's SSH account). It does not expose credential secrets, but authorized Work can push upstream as you using a saved writable credential. Custom Managers may see eligible private catalog metadata. Choose a narrower Manager or pod role when appropriate; later grant changes affect still-valid connections.
- **Pod:** select an existing pod or use its exact connection URL for work scoped to that pod. A Manager's exact URL and a pod or role's exact URL are not interchangeable.

See [Dashboard](reference/dashboard.md) for owner controls and [capabilities](reference/capabilities.md) for prerequisites. Use the connection actually offered to you; the agent-first path below is an early-access capability, not a guarantee that every account has it.

## 3. Build Your Pod

### Path A — ask an authorized Manager

No personal repository, saved Git token or machine is needed for the public-read example. An agent-first account can start with no pods. If the client exposes `manage(command)` and `lynko(pod, command)`, try this request:

> Create a Lynko pod named [pod name] for [topic or purpose].
>
> - Add the Lynko guide: https://github.com/lynko-ai/lynko.
> - Find and add five relevant public GitHub repositories for my topic.
> - Configure appropriate nodes for my purpose.
>
> Reuse existing collections where possible. Verify the resulting pod and tell me what I can do next.

For example, use **Agent Orchestration Research** as the name and **open-source agent orchestration frameworks** as the topic. The client uses its own web or GitHub search; supply links if search is unavailable. Ask it to verify source readiness and the published configuration. A failed or pending import is not a ready collection.

Then ask: "Compare the imported frameworks for my purpose, using their actual documentation and citing the relevant files." This uses the same Manager connection with explicit Work selection, when authorized.

To modify the environment later:

> Rename my Agent Orchestration Research pod to Agent Orchestration and Multi-Agent Systems. Add two relevant repositories not already attached. Ensure CI, Embedding and Skills are configured. Preserve everything else. Validate, publish and verify the changes.

A display-name change requires Full management. A scoped Manager may perform only its granted changes. See [Manager and Work](reference/dsl-cheatsheet.md#manager-and-work) for the staged workflow, identity and recovery rules.

### Path B — configure manually

If Manager access or a prerequisite is unavailable, use Dashboard. Create a pod explicitly if none exists, add collections, and select the pod for Work. You can also do this whenever you prefer manual setup.

**Git repository:**

- Click **+ Add Git Repository**
- Enter the clone URL (e.g., `https://github.com/you/your-repo.git`)
- For private repos, add a personal access token under Credentials first
- The repo syncs automatically

**Google Drive:**
- Click **+ Add Google Drive**
- Paste the folder URL (e.g., `https://drive.google.com/drive/folders/...`) or folder ID
- If not yet connected, a Google login page will appear — sign in to authorize
- If already connected, your existing Google account is used automatically

Registration can precede synchronization. Check source/job status and attach only ready collections. For a failed initial import, resubmit the original registered source in Dashboard or use the original Manager creation key for eligible recovery.

Attach the ready collections to your chosen pod. If you connected before creating it, select the new pod using its displayed connection destination. Test compatibility with your MCP client; [report issues](../../issues/new/choose) if necessary.

## 4. Core Concepts

**Collections** are data sources — a git repo, a Drive folder, a document. Each collection has a reference name you use in commands.

**Pods** are shared agent environments. A pod groups the collections, nodes, roles, and working state for a piece of work. Create pods explicitly to organize different projects; do not assume a default pod exists.

**The DSL** is how agents interact with your content. Operations like `ls()`, `read()`, `grep()` let agents navigate without downloading entire files.

**Nodes** are services attached to your pod. Nodes control what operations are available on your collections:

- **CI** adds `test()` for supported writable Git sources. Manager-created pods include CI and Embedding by default.
- **Runner** (opt-in, BYO machine) adds `run()` for executing arbitrary commands on a target machine you've connected over SSH — useful for builds, scripts, one-off inspections, or anything that needs to happen on a specific host. Add machines in the dashboard's [Compute panel](reference/dashboard.md#compute-panel) — each needs `git` and `tmux` 3.3a or newer ([Machine requirements](reference/dashboard.md#machine-requirements)) — and tick them on the pod's Runner page; Runner uses only its selected machines.
- **Agent** (opt-in) invokes eligible agent harnesses or Custom Agents. Select machines separately on the pod's Agent page and discover the available roles, models and operations via live help. See [Invoking Agents](reference/dsl-cheatsheet.md#invoking-agents).
- **Skills** (opt-in) adds the `skills` surface: every qualified `SKILL.md` across your collections becomes one searchable set — `skills.ls()`, `skills.search("...")` — that you can curate per pod by pinning go-to skills and excluding noise.

Operation availability depends on the attached node, collection prerequisites and effective Work authority. If an operation is absent from `artifacts()`, inspect those conditions rather than assuming a missing node.

**Roles** are named, pod-scoped permission sets. An ordinary author connection has the implicit full-access `author` role; define scoped roles (like a read-only `reviewer`) in Dashboard and connect at `https://mcp.lynko.ai/pods/<pod-id>/as/<role>`. A Manager has a distinct grant that may authorize configuration and explicit Work in selected pods. `whoami()` in Work shows the effective role and capabilities.

**Drafts** are uncommitted changes. When you edit through Lynko, changes are staged as drafts. All read operations — `read()`, `grep()`, `section()`, etc. — transparently show your draft state when one exists, otherwise committed content. Only writes use the `.draft.` prefix. Use `diff()` to compare draft vs committed, and `commit()` to save.

## 5. Your First Session

Once the guide is attached and ready, the guide you're reading becomes navigable through the tool it describes. For an ordinary pod connection, send the DSL below through `lynko(command)`. For a Manager, discover authorized pods with `manage(command="pod-manager[pods].ls()")` and send each Work command through `lynko(pod="<canonical-pod-id>", command="...")`, substituting the actual authorized ID. The DSL inside each command is the same.

Start by seeing what's available in the chosen pod:

```
artifacts()                                  # List all collections and operations
lynko[getting-started.md].toc()              # Navigate this guide through Lynko
```

Then explore a collection:

```
my-project.ls()                              # What files are here?
my-project.ls("src/")                        # What's in src/?
my-project[README.md].read()              # Read the README
```

Navigate structured content:

```
my-project[docs/guide.md].toc()           # See the table of contents
my-project[docs/guide.md].section("Setup") # Read just the Setup section
```

Navigate code:

```
my-project[src/main.go].outline()          # See types, functions, signatures
my-project[src/main.go].expand("Handler")  # Read one function in full
```

Search across files:

```
my-project.grep("TODO")                      # Search everything
my-project[src/].grep("handleAuth")          # Search under src/
my-project[**/*.go].grep("error")            # Search only .go files
```

## 6. Your First Edit

Use an authorized writable Git collection; importing a public repository for reading does not grant upstream write permission.

Make a change:

```
my-project[README.md].draft.edit("old text here", "new text here")
```

Review what changed:

```
my-project.status()                          # Which files have drafts?
my-project.diff()                            # See the actual changes
my-project[README.md].diff()              # Diff for one file
```

Commit when ready:

```
my-project.commit("docs: update README")
```

If you want to undo:

```
my-project[README.md].draft.discard()     # Discard one file's draft
my-project.restore()                         # Discard all drafts
```

## 7. Tips

- **Use multi-command syntax** — put multiple commands in one call, separated by newlines. This is faster and uses fewer round trips.
- **Navigate before reading** — use `toc()`, `outline()`, and `ls()` to find what you need before loading full content. This keeps context usage minimal.
- **Scope your searches** — `my-project[src/].grep("pattern")` is faster and more relevant than searching the entire repo.
- **Check status first** — run `status()` at the start of a session to see if there are pending drafts from a previous session.
- **Use partial paths** — `my-project["handler.go"]` auto-resolves to `src/internal/handler.go` if the filename is unique.

## Next Steps

- Browse the [DSL cheatsheet](reference/dsl-cheatsheet.md) for all operations
- Read the [dashboard guide](reference/dashboard.md) for credentials and collection management
- Load a [skill](skills/) for your workflow
- Read the [FAQ](reference/faq.md) for common questions