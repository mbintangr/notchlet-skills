---
name: notchlet-close
description: Use when closing and archiving a completed Notchlet change. Runs final verification, creates the closure manifest, archives the change locally, and optionally syncs the archive status to the platform.
---

# Close and Archive Notchlet Change

Closure is the final step after delivery. It runs the final eligibility check, creates an immutable closure manifest, archives the local change directory, and syncs the archive status when connected.

## Capability mode (check first)

- **Connected** — authenticated MCP tools are advertised, or `notchlet doctor` reports a workspace binding. Run closure verification, archive locally, then sync the archive to the platform.
- **Local** — no account/platform MCP, but the CLI or offline server is available. Run closure verification and archive locally; remote archive sync stays `sync pending`.
- **Neither** — do repository-only work and report that tracking is unavailable.

Prefer connected whenever present; never silently fall back to local. Never present local archive as a remote archive update.

## Entry criteria

- Implementation is complete and pushed (via `notchlet-implement`).
- Delivery is complete: PR merged, evidence recorded, backlog item set to `DONE` (via `notchlet-deliver`).
- All verification checks pass (`notchlet verify <change> --record` shows all passed).
- All tasks are complete (`notchlet status <change>` shows 0 pending tasks).
- No unresolved blockers remain.
- User authorizes the archive action.

## Step 1 — Final verification

Run the pre-closure checklist:

```bash
notchlet verify <change> --record
notchlet evidence list --change <change>
notchlet status <change>
notchlet validate <change>
```

Confirm:
- [ ] All declared checks pass (no failed, missing, or stale checks)
- [ ] All tasks show completed
- [ ] Validation reports no blockers
- [ ] Evidence is current (snapshot freshness is not stale for critical checks)
- [ ] Definition of Done from delivery is still satisfied

If any check fails, return to `notchlet-implement` or `notchlet-deliver` to fix.

## Step 2 — Preview closure

Run the closure preview to see what will be archived and confirm eligibility:

```bash
notchlet change close <change> --preview
```

This shows:
- Change name and schema
- Artifact completion status
- Task completion status
- Whether delta specs exist and would be synced
- Archive target path (date-prefixed under `changes/archive/`)
- Any warnings (incomplete artifacts/tasks that would be archived with warnings)

**Do not proceed** if preview shows blockers and `--fail-on-blockers` would fail. Resolve blockers first.

## Step 3 — Close and archive

When preview is clean (or user accepts warnings), run the actual archive:

```bash
notchlet change close <change> --baseline-revision <n> --yes
```

Where `<n>` is the current `snapshotRevision` from `notchlet status <change>` or `development_change_get`.

This:
1. Creates the closure manifest (immutable snapshot of the change state)
2. Moves the change directory to `changes/archive/YYYY-MM-DD-<change-name>/`
3. Preserves `.openspec.yaml` and all artifacts
4. The change is now archived and no longer appears in `notchlet change list` (use `--archived` to see it)

## Step 4 — Sync archive status (connected mode only)

If in connected mode and authorized, sync the archive status to the platform:

```bash
notchlet sync push --change <change> --yes
```

This publishes the final snapshot and marks the change as archived on the platform. The backlog item remains `DONE`; the archive is a local/cli tracking layer concept.

## Step 5 — Optional: Clean up Git branch

After archive, the feature branch can be deleted locally and remotely:

```bash
git branch -d <branch-name>
git push origin --delete <branch-name>  # when authorized
```

This is separate from the change archive — the archive preserves all history; branch cleanup is a Git hygiene step.

## Output on success

```markdown
## Archive Complete

**Change:** <change-name>
**Schema:** <schema-name>
**Archived to:** changes/archive/YYYY-MM-DD-<change-name>/
**Specs:** ✓ Synced to main specs (if delta specs existed and were synced)
**All artifacts complete. All tasks complete.**
```

Or with warnings:
```markdown
## Archive Complete (with warnings)

**Change:** <change-name>
**Schema:** <schema-name>
**Archived to:** changes/archive/YYYY-MM-DD-<change-name>/
**Warnings:** 2 incomplete tasks, 1 incomplete artifact
**Specs:** No delta specs
```

## When NOT to use

- To implement or fix code — use `notchlet-implement`
- To deliver (PR, merge, evidence, DONE) — use `notchlet-deliver`
- To review only — use `notchlet-review`
- To plan — use `notchlet-plan`

## Related skills

- `notchlet-deliver` — delivers the work (PR, merge, evidence, sets DONE)
- `notchlet-implement` — implements the changes
- `notchlet-cli` — CLI command reference for verify, evidence, status, sync
- `notchlet-super` — orchestrates the full cycle including closure
- `openspec-archive-change` — OpenSpec-specific archive workflow (if using OpenSpec)

## CLI command reference

**Load `notchlet-cli` skill first for complete command vocabulary, flags, and patterns.**

| Action | Command |
|--------|---------|
| Preview closure | `notchlet change close <change> --preview` |
| Close and archive | `notchlet change close <change> --baseline-revision <n> --yes` |
| List archived changes | `notchlet change list --archived` |
| Restore archived change | `notchlet change restore <change>` |
| Show change details | `notchlet change show <change>` |
| Sync after archive | `notchlet sync push --change <change> --yes` |