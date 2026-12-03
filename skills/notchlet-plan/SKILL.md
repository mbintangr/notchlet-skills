---
name: notchlet-plan
description: Use when turning an idea, ticket, or document into Notchlet backlog items. Grills the request until requirements are unambiguous, then creates or refines epics, stories, and tasks with measurable acceptance criteria, dependencies, verification, and a Definition of Ready before implementation begins.
---

# Plan executable Notchlet backlogs

Planning has two jobs: force the ambiguity out first, then persist a backlog that an implementer can execute without guessing. Do not create items until the grilling reaches a Definition of Ready.

## Capability mode (check first)

- **Connected** — authenticated MCP tools are advertised, or `notchlet doctor` reports a workspace binding. Discover existing platform items and documents first, then **draft and validate the backlog hierarchy locally via CLI** (`change new`, `backlog set`, `change add/apply`, `validate`). Only after the user agrees to the local tree and push preview, run `notchlet sync push --change <root> --tree --yes` to create and link the items on the platform. (If extending an existing platform item, run `notchlet backlog import <key-or-title>` first, add local children/plans, preview, then push.)
- **Local** — no account/platform MCP, but the CLI or offline server is available. Author and validate the exact same local change tree (`notchlet change new`, `notchlet backlog set`, `notchlet change update/add/apply`, `notchlet validate`) and record platform backlog creation as `sync pending`.
- **Neither** — plan in conversation only and report that backlog and tracking are unavailable.

Prefer connected whenever present; never silently fall back to local. Never present a local plan as a platform backlog item.

## Phase A — Grill before planning

Interview the user before writing requirements. Ask in small batches (about 1–3 questions at a time), one decision per question, and adapt based on the answers. Do not dump a questionnaire.

Cover at least:

- **Outcome:** what observable result must exist when this is done?
- **Users and primary path:** who uses it, and what is the happy path?
- **Scope boundaries:** what is explicitly included and explicitly out of scope?
- **Failure modes:** what happens on invalid input, timeout, unauthorized access, partial failure, or empty state?
- **Data and integrations:** does it touch persistence, migrations, external services, permissions, or configuration?
- **Acceptance:** what measurable checks prove each behavior (given/when/then or equivalent)?
- **Dependencies:** what must exist or complete first, with existing item titles and numeric IDs?
- **Verification:** which tests, commands, or evidence demonstrate completion?

Rules:

- Challenge vague answers; "make it better" or "handle errors" is not acceptance criteria.
- Separate stated requirements from assumptions, and ask about genuinely blocking ambiguity only.
- Stop grilling once every Definition of Ready box can be filled. Summarize the resolved requirements back to the user.
- Keep the conversation lightweight for small changes; scale depth to risk, not ceremony.

## Phase B — Discover scope

1. Resolve the product from live workspace context. Search by the requested key/title, read the existing item and bounded context, and avoid duplicates. Prefer refining an existing item that covers the same work.
2. Read relevant BRD/PRD/SRD or CUSTOM documents and linked tickets.
3. Identify deliverables, exclusions, dependencies, and acceptance criteria from the grilling.
4. If extending or decomposing an existing platform epic or story, inspect its current children first and run `notchlet backlog import <key-or-title> --tree` so new local children attach under the existing parent without duplicating it.
5. In local mode, skip platform discovery and operate on the local change tree instead.

## Decompose proportionately

- **Epic:** outcome and measurable completion conditions across the initiative.
- **Story:** a coherent capability verifiable independently, with acceptance criteria and dependency titles/IDs.
- **Task:** actionable implementation or verification work with concrete scope, expected artifacts, and a check proving completion.
- Keep planning lightweight. For a small code change, use the existing item description with a concise outcome and acceptance checks; do not require OpenSpec artifacts, a proposal/design/spec hierarchy, or a new spec/change-management system.
- Include frontend/caller changes, data implications, and release work when the behavior requires them.
- Do not infer assignments, due dates, or urgency without requirements.
- Estimate only when useful, and label estimates provisional.

## Definition of Ready

A story or task is ready for `notchlet-implement` only when:

- [ ] Acceptance criteria are written and measurable (given/when/then or equivalent).
- [ ] Dependencies are listed with existing item titles and numeric IDs, or marked "none".
- [ ] Scope is specific: the capability, route, or component is named.
- [ ] Verification criteria are defined (what test or evidence proves completion).
- [ ] No unresolved blocking dependency remains.

Description template:

```markdown
## Outcome
<observable result and source requirement>

## Scope
- <specific capability, route, or component>

## Acceptance criteria
- <given/when/then or measurable check>

## Dependencies
- <existing item title and numeric ID, or none>

## Verification
- <test/evidence required>
```

## Check Authoring Rules (PREVENTIVE - Avoids closure blockers)

**Every check you create MUST satisfy these rules, or closure will be blocked:**

| Rule | Why | CLI Enforcement |
|------|-----|-----------------|
| **Must have executable command** | Without `--command` or `--kind http --url`, check can never auto-pass | `notchlet validate` warns; `change close` blocks with `acceptance_not_current` |
| **Must link to ≥1 requirement** | Unlinked checks don't count toward requirement coverage | `notchlet status --json` shows `unlinkedChecks`; advisory warning |
| **Must link to ≥1 task** | Evidence won't satisfy task completion without link | `task complete --require-evidence` fails; advisory on close preview |
| **Command must be runnable** | `exit 0` = pass, non-zero = fail; manual checks need separate evidence | `verify --record` runs command; manual checks need `evidence record` |

### Correct Check Creation Pattern

```bash
# ❌ WRONG - no command, no links
notchlet change add <change> check --id CHECK-1 --description "Tests pass" --requirement REQ-1

# ✅ CORRECT - command + requirement + task
notchlet change add <change> check --id CHECK-1 \
  --description "Unit tests pass" \
  --command "npx vitest run src/..." \
  --working-directory aitm-be \
  --requirement REQ-1 \
  --task TASK-1 \
  --revision <n>

# ✅ CORRECT - HTTP check
notchlet change add <change> check --id CHECK-2 \
  --description "API health" \
  --kind http \
  --url "https://api.example.com/health" \
  --requirement REQ-2 \
  --task TASK-2 \
  --revision <n>

# ✅ MANUAL check (explicit - no auto-verify)
notchlet change add <change> check --id CHECK-3 \
  --description "Manual E2E test" \
  --command "echo 'MANUAL: Run E2E scenario'" \
  --requirement REQ-3 \
  --task TASK-3 \
  --revision <n>
# Then after manual test: notchlet evidence record --check CHECK-3 --outcome passed
```

### Pre-Implementation Validation (Run This!)

```bash
# Before implementing, validate the change has no structural issues
notchlet validate <change>

# Check for:
# - Checks without commands
# - Checks without requirement/task links
# - Tasks without requirement links
# - Circular dependencies
```

### Pre-Closure Checklist (Run Before `change close`)

```bash
# 1. All checks have current evidence
notchlet verify <change> --record
notchlet evidence list --change <change>  # All must show "fresh"

# 2. All requirements covered
notchlet status <change> --json | jq '.coverage.requirements[] | select(.covered==false)'

# 3. No unlinked checks
notchlet status <change> --json | jq '.coverage.unlinkedChecks'

# 4. Preview closure
notchlet change close <change> --preview --fail-on-blockers
```

**If any check fails these rules, fix it during planning — not at closure.**

## Phase C — Persist locally, review, then sync to platform

1. Draft and validate the local backlog tree first (`notchlet change new --from tree.json --dry-run` or `notchlet change new <name> --as epic|story|task|subtask [--parent <ref>]`), set planning fields (`notchlet backlog set`), author leaf requirements/checks/tasks, and run `notchlet validate`.
2. Present the local hierarchy (`notchlet change tree`) and — in Connected mode — the zero-write push preview (`notchlet sync push --change <root> --tree`) to the user for agreement.
3. Once the user agrees (Connected mode), run `notchlet sync push --change <root> --tree --yes` so the CLI creates parents before children idempotently on the platform, links `backlog.json`, and syncs snapshots. Verify the synced hierarchy and apply any platform-only fields (such as cross-item dependency notes or assignments) if needed.
4. For existing platform items, fetch the latest description before editing (`notchlet backlog import` or MCP read) and preserve its requirements, evidence, and user-authored content. Pass `expectedDescriptionRevision` on description updates when using MCP directly; reread and reconcile conflicts.

**Mode behavior:** connected — discover existing items, draft and validate the tree locally, get user agreement on the tree preview, then push to the platform via `notchlet sync push --change <root> --tree --yes`. Local — author and validate the local change tree; skip platform push and mark backlog creation as `sync pending`.

## CLI tracking layer (required when available)

**Load `notchlet-cli` skill first for complete command vocabulary, flags, and patterns.**

The CLI holds the executable plan (requirements, checks, scenarios, tasks) and local backlog tree (`backlog.json`). **Use CLI commands for all authoring and validation — never hand-edit JSON files.**

### Connected Mode (Local-First Authoring → Approval → Platform Sync)

```bash
# 0. Optional: if adding children under an existing platform epic/story, import its shell first
notchlet backlog import <parent-key-or-title> [--product-id <id>]

# 1. Draft local backlog hierarchy directly (or import a whole tree plan with --from tree.json)
notchlet change new <epic-slug> --as epic --title "..." [--parent <existing-parent>]
notchlet change new <story-slug> --as story --title "..." --parent <epic-slug>
notchlet change new <task-slug> --as task --title "..." --parent <epic-slug>/<story-slug>

# 2. Set backlog planning fields (description, priority, points, dates)
notchlet backlog set <ref> --description "..." --priority HIGH --points 3

# 3. Author executable requirements, checks, and tasks on leaves
notchlet change update <leaf> --intent "..." --outcome "..." --revision <n>
notchlet change add <leaf> requirement --id REQ-1 --title "..." --description "..." --revision <n>
notchlet change add <leaf> task --id TASK-1 --title "Implement feature" --requirement REQ-1 --revision <n>
notchlet change add <leaf> check --id CHK-1 --requirement REQ-1 --task TASK-1 --command "npm test" --revision <n>
# Or atomic batch for complex plans:
notchlet change apply <leaf> --file plan.json --revision <n>

# 4. Validate locally & preview before touching the platform
notchlet validate <leaf>
notchlet change tree
notchlet sync push --change <root> --tree   # zero-write preview for user approval

# 5. After user agrees to the local backlog tree, create & link on the platform
notchlet sync push --change <root> --tree --yes
notchlet instructions <leaf> --action plan
```

### Local Mode (CLI Only)

```bash
# Same local drafting, planning fields, authoring, and validation steps (1–4 above)
notchlet change new <name> --as epic|story|task|subtask [--parent <ref>]
notchlet backlog set <ref> --description "..." --priority HIGH --points 3
notchlet change update <leaf> --intent "..." --outcome "..." --revision <n>
notchlet change add <leaf> requirement|task|check ... --revision <n>
notchlet validate <leaf>
notchlet change tree
# Skip `sync push`; record platform backlog creation as `sync pending`
```

### Revision Discipline (Required)

- **Always pass `--revision <n>`** on `change update`, `change add`, `change apply`
- Get current revision from `notchlet status <change>` or `notchlet change show <change>`
- Stale revisions fail before writing — prevents lost updates

### Planning Fields (Priority, Points, Dates)

```bash
notchlet backlog set <ref> [--title] [--description] [--priority] [--points] [--start] [--due]
# Publishes to platform with:
notchlet sync push --tree --yes
```

**Never hand-edit `tasks.json` or any `.openspec/` files directly.** Use the CLI for all mutations.

## Exit criteria

- Every planned item meets the Definition of Ready.
- Local: the local change tree is validated (`notchlet validate`, `notchlet change tree`), user-reviewed, and platform backlog creation is reported as `sync pending`.
- Connected: the user approved the local tree, and `notchlet sync push --change <root> --tree --yes` created/linked the epic → stories → tasks hierarchy on the platform.
- The first executable item is ready to start.

## When NOT to use

- To implement an already-planned item — use `notchlet-implement`.
- To review or deliver completed work — use `notchlet-review` or `notchlet-deliver`.
- To set up the MCP connection — use `notchlet-mcp`.

## Related skills

- `notchlet-platform` — resolve the product and backlog item before planning
- `notchlet-implement` — implement after the Definition of Ready is met
- `notchlet-cli` — CLI command reference for change authoring, tasks, validation
- `notchlet-super` — orchestrates the full cycle and holds the CLI command reference
