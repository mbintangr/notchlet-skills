---
name: notchlet-cli
description: Use when you need to understand Notchlet CLI commands, patterns, and workflows. Covers command structure, common flags, change/task/verify/evidence/sync lifecycle, and how to chain commands for efficient development tracking.
---

# Notchlet CLI Reference

This skill provides the command vocabulary and patterns for using the Notchlet CLI as the primary local tracking layer.

## Command Structure

```
notchlet <command> [subcommand] [options]
```

Global options:
- `--json` — Machine-readable JSON output
- `--workspace <root>` / `--root <root>` — Set workspace root
- `--server <url>` — Notchlet server (default: https://pg-api.mbintangr.com)
- `--version` — Show version

## Core Command Groups

### Workspace & Auth
| Command | Purpose |
|---------|---------|
| `notchlet init [path] [--local|--interactive]` | Initialize workspace |
| `notchlet auth login [--server <url>]` | Log in to server |
| `notchlet auth status` | Show auth profile |
| `notchlet workspace bind --server <url> [--product <name>] [--repository <name>] [--rebind]` | Bind checkout to product/repo |
| `notchlet workspace bind --create --name <product> [--org <name>] [--team <name>] [--dry-run]` | Create/adopt product + connect Git remote |
| `notchlet workspace info` | Show binding and config |
| `notchlet doctor` | Diagnose workspace, binding, connectivity |

### Sync Modes
| Command | Purpose |
|---------|---------|
| `notchlet sync mode auto|manual` | Set automatic sync preference |

### Changes
| Command | Purpose |
|---------|---------|
| `notchlet change new <name> [--quick] [--as epic\|story\|task\|subtask --parent <ref>]` | Create change or backlog node |
| `notchlet change new [<name>] --from <plan.json\|tree.json> [--dry-run] [--no-render] [--markdown]` | Import change plan or backlog tree |
| `notchlet change tree [<name\|id\|path>] [--depth <n>]` | Show backlog tree or node subtree |
| `notchlet change list [--archived]` | List active or archived changes |
| `notchlet change show <name\|id>` | Show change details and readiness |
| `notchlet status [<name\|id> \| --change <name\|id>] [--tree]` | Show workspace or change state |
| `notchlet validate <name\|id>` | Validate planning readiness, list blockers |
| `notchlet change restore <name\|id>` | Restore archived change |
| `notchlet change path <name\|id> [artifact]` | Print resolved change or artifact path |
| `notchlet change export <name\|id> [--format json]` | Export change, closure, evidence, artifacts |
| `notchlet change update <name\|id> --intent <text> --outcome <text>` | Update intent/outcome/capability/evidence/run metadata |
| `notchlet change update <name\|id> <kind> <item-id> [fields]` | Edit one authored item in place |
| `notchlet change add <name\|id> requirement\|check\|scenario\|decision\|task [options]` | Add authored content |
| `notchlet change remove <name\|id> requirement\|check\|scenario\|decision\|task <item-id>` | Remove authored content |
| `notchlet change convert <name\|id> --schema quick\|standard [--revision <n>]` | Change schema |
| `notchlet change apply <name\|id> --file <path> [--revision <n>]` | Apply ordered authoring batch atomically |
| `notchlet change render <name\|id> [--check\|--write] [--force] [--markdown] [--tree]` | Render canonical and optional Markdown artifacts |
| `notchlet change plan status <name\|id> \| validate <path> \| sync <name\|id>` | Inspect, validate, accept plan provenance |
| `notchlet change close <name\|id> --preview [--fail-on-blockers] \| --baseline-revision <n> [--yes] [--markdown] [--accept-plan-drift] [--accept-artifact-basis]` | Close and archive a change |

### Tasks
| Command | Purpose |
|---------|---------|
| `notchlet task start <task-name\|id> --change <name\|id> [--revision <n>]` | Start a task |
| `notchlet task complete <task-name\|id> --change <name\|id> [--revision <n>] [--require-evidence]` | Complete a task |
| `notchlet task complete --all --change <name\|id>` | Complete remaining tasks in dependency order |
| `notchlet task update <change-name\|id> <task-name\|id> <status> [revision]` | Update task status |

### Verification & Evidence
| Command | Purpose |
|---------|---------|
| `notchlet verify <name\|id> [--check <id,...>] [--requirement <id,...>] [--scenario <id,...>] [--task <id,...>] [--record]` | Run checks, optionally record evidence |
| `notchlet verify <name\|id> --tree [--record] [--serve]` | Verify every open node deepest-first |
| `notchlet verify <name\|id> --serve [--keep-running] [--environment KEY=value] [--setup <cmd>] [--save-setup] [--teardown <cmd>] [--repeat <n>] [--check-setup-idempotence --setup-state <path>...]` | Own app lifecycle around checks |
| `notchlet verify <name\|id> --record --capture-url <url> [--browser <path>] [--viewport <w>x<h>] [--wait-for <selector>] [--settle-ms <n>] [--full-page]` | Capture screenshot and DOM |
| `notchlet closure verify <name\|id> [--tree]` | Verify archived closure manifests |
| `notchlet evidence record --change <name\|id> [--file <json-path>] [--summary <text>] [--kind <kind>] [--outcome <state>] [--capture-url <url>]` | Record evidence |
| `notchlet evidence list --change <name\|id> [--check\|--requirement\|--task <id>] [--stale] [--failed]` | List scoped evidence with freshness |

### Sync & Checkpoints
| Command | Purpose |
|---------|---------|
| `notchlet sync status --change <name\|id> [--tree]` | Show sync state |
| `notchlet sync push --change <name\|id> [--yes] [--keep-local] [--tree]` | Push local change to remote |
| `notchlet sync pull --change <name\|id> [--yes] [--keep-local] [--tree] [--import-new]` | Pull remote change to local |
| `notchlet sync resolve --change <name\|id> --keep-local` | Resolve conflict |
| `notchlet sync deliver --change <name\|id> --status DONE [--with-children] [--summary <text>]` | Deliver synchronized change to backlog |
| `notchlet checkpoint --change <name\|id> --name <name> [--summary <text>] [--backlog-status TODO\|IN_PROGRESS\|IN_REVIEW\|DONE]` | Create remote checkpoint |

### Backlog Import
| Command | Purpose |
|---------|---------|
| `notchlet backlog import <item-key\|title\|id> [--product-id <id>]` | Import backlog item as change |
| `notchlet backlog import <item-key\|title\|id> --tree [--no-children] [--no-ancestors]` | Import platform subtree as nested changes |
| `notchlet backlog set <ref> [--title] [--description] [--priority] [--points] [--start] [--due]` | Author local planning fields |

### Git Issues
| Command | Purpose |
|---------|---------|
| `notchlet_git_issue_create` (MCP) | Create/reconcile GitHub/GitLab issue |
| `notchlet_git_issue_link` (MCP) | Link backlog item to existing issue |
| `notchlet_git_issue_sync` (MCP) | Sync backlog item issue to remote |
| `notchlet_git_issues_list` (MCP) | List remote issues for product |

### Instructions & Schema
| Command | Purpose |
|---------|---------|
| `notchlet instructions <change-name\|id> [--action plan\|revise\|implement\|verify\|resume]` | Get workflow instructions |
| `notchlet schema [name] [--dir]` | List or print shipped JSON schemas |
| `notchlet client init\|update <agent> [--apply]` | Install client guidance (skills) |

## Common Workflows

### 1. Initialize & Bind (First Time)
```bash
notchlet init
notchlet auth login
notchlet workspace bind --create --name "My Product" --org "My Org" --team "My Team"
# OR bind to existing:
notchlet workspace bind --server https://pg-api.mbintangr.com --product "My Product" --repository "my-repo"
```

### 2. Draft Backlog Tree Locally (or Import Existing Platform Item)
```bash
# New work (recommended): draft local hierarchy first
notchlet change new my-epic --as epic --title "My Epic"
notchlet change new my-story --as story --title "My Story" --parent my-epic
notchlet change new my-task --as task --title "My Task" --parent my-epic/my-story
# Or import a full declarative tree plan:
notchlet change new --from tree.json --dry-run
notchlet change new --from tree.json

# Set planning fields (description, priority, points, dates)
notchlet backlog set my-epic/my-story/my-task --description "..." --priority HIGH --points 3
notchlet change tree
notchlet status my-epic --tree

# Existing platform item only: import into local tree
notchlet backlog import APP-123 [--tree]
```

### 3. Author Plan, Validate, Preview & Sync to Platform
```bash
notchlet change update my-task --intent "..." --outcome "..." --revision <n>
notchlet change add my-task requirement --id REQ-1 --title "..." --description "..." --revision <n>
notchlet change add my-task task --id TASK-1 --title "Implement feature" --requirement REQ-1 --revision <n>
notchlet change add my-task check --id CHK-1 --requirement REQ-1 --task TASK-1 --command "npm test" --revision <n>
# Or atomic batch:
notchlet change apply my-task --file plan.json --revision <n>

# Validate locally before touching the platform
notchlet validate my-task

# Connected mode: preview, get user agreement, then create & link on platform
notchlet sync push --change my-epic --tree
notchlet sync push --change my-epic --tree --yes
```

### 4. Implement with Tasks & Verification
```bash
notchlet task start TASK-1 --change APP-123
# ... write code ...
notchlet verify APP-123 --record
notchlet evidence list --change APP-123
notchlet task complete TASK-1 --change APP-123 --require-evidence
```

### 5. Delivery Flow
```bash
# Push implementation
git push origin feat/APP-123-slug

# Verify all checks pass
notchlet verify APP-123 --record
notchlet status APP-123

# Close locally (archive)
notchlet change close APP-123 --preview
notchlet change close APP-123 --baseline-revision 5 --yes

# Sync to platform (connected mode)
notchlet sync push --change APP-123 --yes
notchlet sync deliver --change APP-123 --status DONE
```

### 6. Subtree Sync (Parent + Children)
```bash
# Push entire tree
notchlet sync push --change APP-123 --tree --yes

# Pull entire tree (import new children)
notchlet sync pull --change APP-123 --tree --import-new
```

## Key Patterns

### Revision Discipline
- Always pass `--revision <n>` on authoring writes (`change update`, `change add`, `change apply`, `task start/complete`)
- Get current revision from `notchlet status <change>` or `notchlet change show <change>`
- Stale revisions fail before writing — prevents lost updates

### Change Tree Hierarchy
- Parent changes are rollups (`--as epic|story|task|subtask`)
- Plan leaf work on leaves only
- `task start/complete` on parent fails with `rollup_node`
- Close children bottom-up before parent
- `notchlet status --tree` shows hierarchy with counts

### Verification & Evidence
- `verify --record` records evidence automatically
- `evidence list --change` shows freshness (stale/fresh/unknown)
- `verify --tree` runs all leaves deepest-first
- `verify --serve` manages app lifecycle for integration tests

### Sync Modes
- `sync mode auto` — auto-push on local commits (when bound)
- `sync mode manual` — explicit push/pull only
- `--tree` operates on entire subtree (ancestors first on push)
- `--yes` skips confirmation; without it, push is zero-write preview

### Connected vs Local Mode
| Action | Connected | Local |
|--------|-----------|-------|
| Backlog create | Local tree + `validate` → user approval → `sync push --tree --yes` | Local tree + `validate` + `sync pending` |
| Issue link | `notchlet_git_issue_create` | Provider CLI + `sync pending` |
| Status DONE | Platform update | Local evidence + `sync pending` |
| Archive sync | `sync push` after close | `sync pending` until connectivity |

## Common Flags Reference

| Flag | Commands | Purpose |
|------|----------|---------|
| `--revision <n>` | `change update/add/apply`, `task start/complete` | Optimistic locking |
| `--yes` | `sync push/pull/deliver`, `change close`, `checkpoint` | Skip confirmation |
| `--tree` | `sync push/pull/status`, `status`, `verify`, `change tree` | Operate on subtree |
| `--record` | `verify` | Record evidence from check results |
| `--require-evidence` | `task complete` | Block completion without evidence |
| `--json` | All | Machine-readable output |
| `--dry-run` | `change new --from`, `workspace bind --create` | Preview without writes |
| `--fail-on-blockers` | `change close --preview` | Fail preview if blockers exist |
| `--baseline-revision <n>` | `change close` | Snapshot revision to archive |
| `--keep-local` | `sync resolve`, `sync push/pull` | Keep local changes on conflict |

## JSON Output Patterns

Use `--json` for scripting:

```bash
notchlet status APP-123 --json
notchlet change show APP-123 --json
notchlet verify APP-123 --record --json
notchlet evidence list --change APP-123 --json
notchlet sync status --change APP-123 --json
```

Key JSON fields:
- `status`: change status (open/archived)
- `revision`: current authoring revision
- `snapshotRevision`: current synced snapshot revision
- `tasks`: {total, completed, items[]}
- `verification`: {status, missing[], failed[], stale[]}
- `evidence`: [{id, kind, outcome, summary, capturedAt, snapshotFreshness}]
- `sync`: {localRevision, remoteRevision, status}

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `setup_required` | No workspace init | Run `notchlet init` |
| `not_bound` | No workspace bind | Run `notchlet workspace bind` |
| `revision_conflict` | Stale `--revision` | Re-read status, use current revision |
| `rollup_node` | Task on parent change | Operate on leaf change |
| `sync_divergence` | Local/remote drift | `sync status`, then `sync push/pull --yes` |
| `baseline_revision_mismatch` | Wrong `--baseline-revision` | Use current `snapshotRevision` |
| `auth_required` | Not logged in | `notchlet auth login` |
| `no_check_commands` | Check has no `--command`/`--kind http` | Add command or record manual evidence |
| `acceptance_not_current` | Check evidence stale/missing | Run `verify --record` for that check |
| `unlinked_checks` | Check not linked to requirement/task | `change update check <id> --requirement X --task Y` |

## Check Authoring Quick Reference (PREVENTIVE)

**Every check MUST have these to avoid closure blockers:**

```bash
# Minimal viable check (auto-verified)
notchlet change add <change> check --id CHK-1 \
  --description "Unit tests pass" \
  --command "npx vitest run" \
  --working-directory ./ \
  --requirement REQ-1 \
  --task TASK-1 \
  --revision <n>

# HTTP check
notchlet change add <change> check --id CHK-2 \
  --description "API healthy" \
  --kind http \
  --url "https://api.example.com/health" \
  --requirement REQ-2 \
  --task TASK-2 \
  --revision <n>

# Manual check (explicit - won't auto-verify)
notchlet change add <change> check --id CHK-3 \
  --description "Manual E2E" \
  --command "echo 'MANUAL: Run E2E test'" \
  --requirement REQ-3 \
  --task TASK-3 \
  --revision <n>
# After manual test: notchlet evidence record --change <c> --check CHK-3 --outcome passed
```

**Pre-flight before any phase transition:**

```bash
# 1. Validate structure (run after authoring checks/tasks)
notchlet validate <change>

# 2. Before implement: all checks have commands + links
notchlet status <change> --json | jq '.coverage.unlinkedChecks, .checks[] | select(.command==null and .kind!="http")'

# 3. Before deliver: all evidence fresh
notchlet verify <change> --record
notchlet evidence list --change <change>  # All "fresh"

# 4. Before close: preview with strict mode
notchlet change close <change> --preview --fail-on-blockers
```

## When to Use This Skill

- Before running any Notchlet CLI command
- When designing a CLI-driven workflow
- When debugging CLI errors
- When chaining multiple CLI commands
- When teaching another agent the CLI patterns

## Related Skills

- `notchlet-plan` — Authoring requirements/checks/tasks via CLI
- `notchlet-implement` — Task start/complete, verify during implementation
- `notchlet-deliver` — Sync push/deliver, change close
- `notchlet-close` — Final archive and sync
- `notchlet-super` — Full cycle orchestration