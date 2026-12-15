---
name: lynko-manage
description: >
  Assemble, inspect, modify and verify Lynko pods through an authorized Manager
  connection. Use when asked to create a research or development environment,
  import or reuse sources, rename a pod, change its attachments or configuration,
  or recover an interrupted staged publication. For work inside a pod, select
  the authorized Work destination and use the relevant content skill instead.
---

# Manage Lynko Pods

Use the live Manager operation help as the syntax authority. This skill is not
required for first use and does not grant permissions. For worked examples,
see [Manager and Work](../../reference/dsl-cheatsheet.md#manager-and-work).

## 1. Discover the current environment

- Check for the Manager tool `manage(command)` and explicit Work tool
  `lynko(pod, command)`. An ordinary pod connection is not a Manager.
- Inside `manage`, start with `pod-manager[pods].ls()` and
  `pod-manager.help()`. Discover collections, nodes and other resources as
  needed. Empty catalogs can be valid.
- Resolve an existing pod to its canonical selector before editing. Display
  names can repeat and are not addresses. Confirm an ambiguous target with
  the user rather than guessing. Follow current authority and readiness.

## 2. Assemble a new pod

- Clarify the purpose, sources and needed capabilities from the request.
  Use the client's available repository search or supplied links; Lynko
  does not search the public web for repositories.
- Reuse eligible matching sources; create only missing ones. Preserve the
  original source idempotency key and parameters on retry. Follow returned
  jobs and verify readiness. Source creation does not attach a collection.
  For missing private credentials, direct the owner to Dashboard; never
  request secret values in chat.
- Choose a fresh pod creation key. Use `pod-manager.help("draft")` to build
  one YAML string for `draft(content)`, not a DSL object. Collections and
  nodes map reference names to canonical IDs. Omit unnecessary execution
  selections; if specifying nodes, keep CI and Embedding and add only
  authorized, suitable capabilities.
- Inspect the staged manifest and diff. Validate, then publish with the
  actual latest returned generation. Record the canonical pod selector
  returned by the publication receipt.

## 3. Modify an existing pod

- Read the canonical receiver, inspect its status and pending diff, and
  preserve unrelated staged changes. Do not recreate a pod to rename it.
- Use `draft.edit(old, new)` against the actual staged text. Collection
  and node maps describe desired state; deleting an entry may detach it.
  Keep protected fields and unrelated configuration intact.
- Only current Full management may supply an existing-pod display name.
  Omission preserves it. If the captured base lacked a name, adding one
  requires a successful current validation. Names never change pod IDs,
  short IDs or existing aliases.
- Inspect the diff, validate and commit with the actual generation on the
  canonical receiver. Review unexpected effects before publishing.

## 4. Recover and verify

- On uncertain creation or publication, inspect status or replay the
  identical guarded commit. Never allocate another key merely to retry.
  Completed creation-key reads and diffs can return a receipt pointer,
  not a live manifest. Use its canonical ID for current pod operations.
- On invalid input, use the staged diff and focused help to repair it.
  On conflict, inspect the current state; do not blindly overwrite or
  discard a stage. A private-stage discard is not pod deletion.
- Read back the published identity, display name, attachments and any
  requested configuration. Verify source readiness and the intended
  Work operation with `lynko(pod="<canonical-pod-id>", command="artifacts()")`
  or an appropriate content operation when authorized.
- Report what was actually published, verified, pending or refused.
  Receipts and advisory capability summaries are not permission grants.
