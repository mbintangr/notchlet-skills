---
name: notchlet-super
description: Use when you want to run the complete Notchlet-driven development cycle end-to-end — grill and plan, create backlogs, create the Git issue and branch, develop, push, open a PR, review it against the backlog description, fix, merge, and mark done — with authorization gates at every external side effect. Resume valid in-progress work instead of restarting completed phases.
---

# Notchlet Super — full-cycle orchestrator

Drive work from idea to merged using the Notchlet platform for requirements and status, Git for implementation truth, and the Notchlet CLI as the primary local tracking layer.

## Capability mode (check first)

Decide the mode once per session and reuse it unless connectivity changes:

- **Connected** — authenticated MCP tools are advertised, or `notchlet doctor` reports a workspace binding. The platform is the authority for requirements and status; the CLI is the primary local tracking layer.
- **Local** — no account/platform MCP, but the CLI or offline server is available. The CLI is the primary workflow for the plan, tasks, and evidence; platform-only steps are deferred as `sync pending`.
- **Neither** — do repository-only work and report that tracking is unavailable.

Prefer connected whenever it is present. Never silently fall back to local because local always works. Never present local evidence, local closure, or a local status as a remote update. When connectivity returns, run `notchlet sync status --change <change>`, reconcile, and sync only when authorized.

## The base flow

| Step | Phase | Agent action | Authorization gate |
|------|-------|--------------|--------------------|
| 1 | Plan & grill | Interrogate the request until requirements are unambiguous, then produce a plan. | — |
| 2 | Create backlogs | Draft & validate the epic → stories → tasks tree locally via CLI (`change new`, `backlog set`, `validate`), preview (`change tree`, `sync push --tree`), then sync to Notchlet (`sync push --tree --yes`). | Confirm local backlog tree before syncing to platform |
| 3 | Implement | Create/link the Git issue, create the branch from the item, checkout locally, develop, run checks, commit, push. | Confirm issue + branch; confirm push |
| 4 | Deliver | Open a PR, review it against the backlog description, fix/commit/push if rejected, merge. | Confirm PR; confirm merge |
| 5 | Done | Record evidence, set the backlog item to DONE, sync the Git issue. | Confirm DONE |
| 6 | Close | Run final verification, create closure manifest, archive the change locally, sync archive status. | Confirm archive |

Never combine gates silently. If the user pre-authorizes a group of actions, that authorization applies only to the stated scope.

Git steps (issue, branch, commit, push, PR, merge) run in both modes. Platform steps (backlog sync/create/verify, Notchlet issue linking, remote status, `DONE`) are required in connected mode and deferred as `sync pending` in local mode.

## Phase 1 — Plan & grill (`notchlet-plan`)

Ask before writing anything:

- What outcome must be observable when this is done?
- Who uses it, and what is the primary path?
- What is explicitly out of scope?
- What are the failure modes and edge cases?
- Does it touch data, migrations, integrations, or permissions?
- How will we verify it (tests, commands, evidence)?
- What dependencies or blockers exist?

Ask in small batches, one decision per question, and stop when the Definition of Ready can be met. Summarize the answers back to the user before creating backlog items.

**Proceed when:** the plan is confirmed.

## Phase 2 — Create backlogs (`notchlet-plan`)

- Resolve the product and check for existing items/documents on the platform first (connected mode); refine instead of duplicating. If extending an existing platform epic or story, import its shell first with `notchlet backlog import <key-or-title> --tree`.
- Draft the epic → stories → tasks hierarchy locally via CLI (`notchlet change new <name> --as epic|story|task|subtask [--parent <ref>]` or `notchlet change new --from tree.json`), set planning metadata (`notchlet backlog set`), author leaf requirements/tasks/checks from the leaves, and run `notchlet validate`.
- Apply the Definition of Ready: measurable acceptance criteria, dependencies (or "none"), specific scope, verification criteria, no blocking dependency.
- Use the description template: Outcome / Scope / Acceptance criteria / Dependencies / Verification.
- Present `notchlet change tree` (and `notchlet sync push --change <root> --tree` dry-run preview in connected mode) for user agreement before creating items on the platform.

**Mode behavior:** connected — once the user agrees to the drafted local tree, run `notchlet sync push --change <root> --tree --yes` to create parents before children idempotently on the platform, link `backlog.json`, and sync snapshots (then verify synced items). Local — keep the validated local hierarchy (`notchlet change tree`) and record platform backlog creation as `sync pending`.

**Proceed when:** the local backlog tree is validated, user-approved, and (in connected mode) synced to the platform via `sync push --tree --yes` with the first eligible leaf ready.

## Phase 3 — Implement (`notchlet-implement`)

For the selected backlog item:

1. **Create the Git issue** with `notchlet_git_issue_create` (or `notchlet_git_issue_link` for an existing issue). Verify the returned issue number/URL.
2. **Create the branch** as `<type>/<backlog-key>-<slug>` (for example `feat/APP-42-slack-toggle`) from an up-to-date `main`/`develop`.
3. **Checkout the branch locally.**
4. Set the item to `IN_PROGRESS`.
5. Implement the complete behavior, including authorization, validation, failure handling, and caller integration.
6. Run focused checks: lint, type-check, unit tests, and integration tests where relevant.
7. Commit with a conventional message referencing the backlog key.
8. Push when authorized.
9. Add an `### Agent checkpoint` comment with approach, changed files, exact check results, branch/commit, blockers, and next action.

**Mode behavior:** connected — create/link the issue with the Notchlet Git issue tools, ensure the local change is synced (via `sync push --tree --yes` from Phase 2, or `notchlet backlog import` if starting from an existing platform-only item), and use `task start/complete` plus `verify --record` as you go. Local — create the provider issue if a provider CLI is available (link it later), execute the first eligible leaf from `notchlet change tree`, use that leaf change for tasks/verify, close leaves bottom-up, and mark the Notchlet issue link `sync pending`.

**Proceed when:** implementation is pushed (or the user chooses to stop at the local commit).

Do not open a PR here; that belongs to delivery.

## Phase 4 — Deliver (`notchlet-deliver`, review via `notchlet-review`)

1. **Open the PR** from the feature branch into the target branch. Reference the backlog key in the title and body and link the Git issue.
2. **Review against the backlog description** and every acceptance criterion using `notchlet-review`.
3. **If changes are requested:** return to implementation, fix, commit, push, and re-review the changed scope.
4. **Merge the PR** when authorized.
5. Verify the PR actually merged; a closed-unmerged PR is not merge proof.

**Mode behavior:** connected — record review evidence and set the item to `IN_REVIEW` through the platform. Local — review against the local change requirements and record evidence locally; remote status stays `sync pending`. Local without a Git remote: skip PR/merge and deliver locally.

Do not deploy or publish as part of this step unless separately authorized.

## Phase 5 — Done (`notchlet-deliver`)

- Check the Definition of Done: every acceptance criterion has evidence, checks pass, review approved, PR merged, no blockers, and no open required children.
- Record a `### Development evidence` comment.
- Set the item to `DONE` and confirm the returned state.
- Sync the Git issue when authorized. `RESOLVED` is not `CLOSED`.
- Watch for regressions; create a follow-up item if delivery breaks something.

**Mode behavior:** connected — record remote evidence, set `DONE`, and sync the issue. Local — record local evidence, mark remote `DONE` and issue sync as `sync pending` until connectivity returns.

## Phase 6 — Close (`notchlet-close`)

- Run final verification: `notchlet verify <change> --record`, `notchlet evidence list --change <change>`, `notchlet status <change>`, `notchlet validate <change>`.
- Preview closure: `notchlet change close <change> --preview`.
- Close and archive: `notchlet change close <change> --baseline-revision <n> --yes` (where `<n>` is the current snapshotRevision).
- Sync archive status (connected): `notchlet sync push --change <change> --yes`.
- Optional: Clean up Git branch locally and remotely.

**Mode behavior:** connected — archive locally, then sync archive to platform. Local — archive locally only; remote archive sync stays `sync pending`.

Do not skip closure; unarchived changes accumulate and block workspace hygiene.

## Resume current work

Before starting any phase, inspect state and skip what is already valid:

- `git branch --show-current`, `git status --short`, recent commits.
- Existing backlog item, Git issue, open PR, and (if used) local change.
- Continue by state: no plan → plan; plan exists → implement; branch pushed → open PR; PR open → review; approved → merge; merged → evidence and DONE; DONE → close/archive.

Reuse a valid MCP connection, workspace binding, product, repository, item, and branch. Do not restart setup, re-plan, or recreate issues/branches that already exist. If two records disagree (for example a local commit but no issue), reconcile rather than duplicating.

## CLI tracking layer (primary when available)

**LOAD `notchlet-cli` SKILL FIRST** — it contains the complete command vocabulary, all flags, patterns, error handling, and JSON output schemas. Every phase below uses CLI commands; do not hand-edit JSON files.

The CLI holds the executable plan, task progress, verification, and evidence. It is required whenever available: in connected mode it mirrors the platform backlog and syncs; in local mode it is the only tracking store until sync is possible. The Git steps still run in either mode.

### Phase 0: Setup & Workspace Binding
```bash
# Initialize workspace (local or connected)
notchlet init [--local --client opencode|--interactive]

# Connect to platform workspace
notchlet workspace bind --server <url> [--product <name>] [--repository <name>] [--rebind]
# Or create new product
notchlet workspace bind --create --name <product> [--org <name>] [--team <name>] [--dry-run]

# Diagnose connectivity
notchlet doctor
```

### Phase-by-Phase CLI Commands

#### Phase 1-2: Plan & Create Backlogs
```bash
# Draft local backlog tree first (or import an existing platform parent/item)
notchlet backlog import <key-or-title>   # only when starting from/extending an existing platform item
notchlet change new <name> --as epic|story|task|subtask [--parent <ref>]
notchlet backlog set <ref> --description "..." --priority HIGH --points 3

# Author executable requirements, tasks, and checks on leaves
notchlet change update <change> --intent "..." --outcome "..." --revision <n>
notchlet change add <change> requirement --id REQ-1 --title "..." --description "..." --revision <n>
notchlet change add <change> task --id TASK-1 --title "Implement feature" --requirement REQ-1 --revision <n>
notchlet change add <change> check --id CHK-1 --requirement REQ-1 --task TASK-1 --command "npm test" --revision <n>
notchlet change apply <change> --file <plan.json> --revision <n>
notchlet validate <change>
notchlet change tree
notchlet instructions <change> --action plan|implement|verify|resume|revise
notchlet instructions <change> --action plan
notchlet instructions <change> --action revise

# Connected: preview and sync to platform after user agrees to the local tree
notchlet sync push --change <root> --tree        # zero-write preview
notchlet sync push --change <root> --tree --yes  # creates & links items on platform
# Local: skip sync push and keep platform backlog creation as `sync pending`
```

#### Phase 3: Implement
```bash
# Start task (always with revision)
notchlet task start TASK-1 --change <change> --revision <n>

# Run checks and record evidence
notchlet verify <change> --record
notchlet evidence list --change <change>

# Complete task (require evidence)
notchlet task complete TASK-1 --change <change> --revision <n> --require-evidence

# Checkpoint at milestones
notchlet checkpoint --change <change> --name "pre-merge" --summary "..."

# Inspect state
notchlet status <change>
notchlet instructions <change> --action implement
notchlet instructions <change> --action verify
```

#### Phase 4-5: Deliver & Done
```bash
# Final verification
notchlet verify <change> --record
notchlet evidence list --change <change>

# Preview and close locally
notchlet change close <change> --preview [--fail-on-blockers]
notchlet change close <change> --baseline-revision <n> --yes

# Connected: sync to platform
notchlet sync status|push|pull --change
notchlet sync push --change <change> --yes
notchlet sync deliver --change <change> --status DONE [--with-children]

# Subtree operations
notchlet sync push --change <change> --tree --yes
notchlet sync pull --change <change> --tree --import-new
notchlet instructions <change> --action resume
```

#### Phase 6: Close
```bash
# Already covered in deliver phase (change close + sync push)
# Archive management
notchlet change list --archived
notchlet change restore <change>
notchlet instructions <change> --action resume
```

### Revision Discipline (Mandatory)

- **Always pass `--revision <n>`** on `change update/add/apply`, `task start/complete`
- Get current revision: `notchlet status <change>` or `notchlet change show <change>`
- Stale revisions fail before writing — prevents lost updates

### Key Flags Summary

| Flag | Commands | Purpose |
|------|----------|---------|
| `--revision <n>` | `change update/add/apply`, `task start/complete` | Optimistic locking |
| `--yes` | `sync push/pull/deliver`, `change close` | Skip confirmation |
| `--tree` | `sync push/pull/status`, `status`, `verify`, `change tree` | Operate on subtree |
| `--record` | `verify` | Record evidence from check results |
| `--require-evidence` | `task complete` | Block completion without evidence |
| `--preview` | `change close` | Dry-run showing what will be archived |
| `--fail-on-blockers` | `change close --preview` | Fail if incomplete artifacts/tasks |
| `--baseline-revision <n>` | `change close` | Snapshot revision to archive |
| `--with-children` | `sync deliver` | Deliver subtree bottom-up |
| `--keep-local` | `sync resolve/push/pull` | Keep local on conflict |

### JSON Output (for scripting)

```bash
notchlet status <change> --json
notchlet verify <change> --record --json
notchlet evidence list --change <change> --json
notchlet sync status --change <change> --json
```

**Rules:** Never hand-edit `tasks.json`; pass `--revision` on all authoring writes; local closure, remote delivery, PR merge, and deployment are separate outcomes. In connected mode, sync changes back after delivery. Delivery evaluation inspects provider state; it does not merge or deploy.

## Safety

- [ ] Never push, open or merge a PR, deploy, or set DONE without explicit authorization. Create the remote issue and branch only behind the start-development gate.
- [ ] Prefer connected mode whenever platform MCP is available; never silently default to local-only.
- [ ] Never claim a tool succeeded when it returned an error or was unavailable.
- [ ] Never present local evidence, local closure, or local status as a remote update.
- [ ] Never fabricate check results, evidence, issue numbers, or PR URLs.
- [ ] Never write secrets or credentials into comments, branches, commits, or config.
- [ ] Never mark a parent DONE while required children remain open.
- [ ] Never treat a local commit, closed-unmerged PR, or `RESOLVED` ticket as proof of completion.

## Skills orchestrated

- `notchlet-mcp` — connection setup only when needed
- `notchlet-platform` — product and item resolution
- `notchlet-plan` — grilling, decomposition, Definition of Ready
- `notchlet-implement` — issue, branch, code, checks, commit, push
- `notchlet-review` — PR review against the backlog description
- `notchlet-deliver` — PR, merge, evidence, status, issue sync
- `notchlet-close` — final verification, closure manifest, archive, sync
- `notchlet-cli` — CLI command reference, patterns, and workflows