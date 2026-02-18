# Sub-Agent Output Contracts

Every sub-agent must end their response with a structured OUTPUT block. This ensures the orchestrators can parse results reliably.

## Contract Format

All agents end with:
```
---OUTPUT---
key: value
key: [list, items]
key: value
---END---
```

---

## Skill Output Contracts

### feature-orchestrator:planner

Output when planning is complete:

```
---OUTPUT---
workflow_slug: [slug]
path: .claude/plans/[slug]/
features_planned: [count]
execution_levels: [count]
total_checkboxes: [count]
status: complete
---END---
```

**Pass condition:** `status: complete`

### feature-orchestrator:executor

Output when execution is complete:

```
---OUTPUT---
workflow_slug: [slug]
features_completed: [count]
features_blocked: [count]
commits: [list of hashes]
status: [complete/partial/blocked]
---END---
```

**Pass condition:** `status: complete`

---

## Implementation Contract - contracted-executor

Used by executor for feature implementation:

```
---OUTPUT---
feature: [name]
status: [complete/blocked]
files_changed: [file1.ts, file2.ts]
files_created: [file1.ts] or "none"
tests_added: [count] or 0
tests_passing: [true/false/skipped]
todo_checkboxes_completed: [count]
blocker: [description] or "none"
---END---
```

**Pass condition:** `status: complete`

---

## Fix Cycle Contract - contracted-executor

Used when review requests changes:

```
---OUTPUT---
feature: [name]
issues_fixed: [list]
tests_passing: [true/false/skipped]
status: [fixed/blocked]
---END---
```

**Pass condition:** `status: fixed`

---

## Commit Contract - contracted-executor

Used by executor to create commits:

```
---OUTPUT---
commit_hash: [short hash]
files_committed: [count]
status: [complete/failed]
---END---
```

**Pass condition:** `status: complete`

---

## todo-doc-generator Contract

Used by planner for creating TODO.md files:

```
---OUTPUT---
path: .claude/plans/[workflow]/features/[slug]-TODO.md
dependencies: [feature1, feature2] or "none"
priority: [1-5]
phases: [count]
total_checkboxes: [count]
---END---
```

**Pass condition:** path written

---

## contracted-executor Contract

Used for: State updates, MASTER.md updates, implementation, and all execution tasks.

```
---OUTPUT---
status: [complete/blocked]
summary: [1-2 sentence description]
files_changed: [file1.ts, file2.ts] or "none"
files_created: [file1.ts] or "none"
blockers: [description] or "none"
---END---
```

**Pass condition:** `status: complete`

---

## Sense Check Contract

Used by executor for verifying completed features haven't regressed:

```
---OUTPUT---
feature: [feature-name]
tests_passing: [true/false/no-tests]
build_passes: [true/false]
regression_issues: [list] or "none"
status: [pass/fail]
---END---
```

**Pass condition:** `status: pass`

---

## Integration Checkpoint Contract

Used by executor after each level completes:

```
---OUTPUT---
level: [N]
checkpoints_verified: [count]
checkpoints_passed: [count]
checkpoints_failed: [count]
failures: [list with details] or "none"
ready_for_next_level: [true/false]
---END---
```

**Pass condition:** `ready_for_next_level: true`

---

## Contract Summary

| Agent | Key Fields | Pass Condition | Used By |
|-------|------------|----------------|---------|
| `feature-orchestrator:planner` | workflow_slug, status | `status: complete` | User |
| `feature-orchestrator:executor` | features_completed, status | `status: complete` | User |
| `contracted-executor` (impl) | status, tests_passing | `status: complete` | Executor |
| `todo-doc-generator` | path, dependencies | path written | Planner |
| `contracted-executor` (general) | status, blockers | `status: complete` | Both |
| sense-check | status, regression_issues | `status: pass` | Executor |
| integration-checkpoint | ready_for_next_level | `ready_for_next_level: true` | Executor |

---

## Executor Loop Pattern

The executor orchestrates this flow for each feature:

```
1. Implementation → contracted-executor
   ↓
2. Self-Review (within implementation agent)
   ↓ (if issues → fix immediately, max 3 iterations)
3. TODO Validation (within implementation agent)
   ↓
4. Commit → contracted-executor
   ↓
5. State Update → contracted-executor
```

The executor only reads OUTPUT blocks and spawns the next appropriate agent.
