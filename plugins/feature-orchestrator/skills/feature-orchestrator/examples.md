# Feature Orchestrator Examples

## Split Architecture (v5)

The feature orchestrator is split into two skills:

1. **`feature-orchestrator:planner`** - Creates TODO docs, resolves dependencies, generates MASTER.md
2. **`feature-orchestrator:executor`** - Executes features through Implementation → Review → Commit

This separation provides:
- **Clear responsibilities**: Planner handles planning, executor handles execution
- **Resumability**: Executor can resume from any point without re-planning
- **Flexibility**: Run planner once, executor multiple times if needed

---

## Complete Workflow

### Step 1: Plan

```
User: /feature-orchestrator:planner auth, payments, dashboard
```

The planner:
1. Parses features
2. Generates PROJECT_SPEC.md (integration blueprint)
3. Spawns `todo-doc-generator` for each (parallel)
4. Resolves dependencies → calculates execution levels
5. Creates MASTER.md and state.json

**Planner Output:**
```
---PLANNER COMPLETE---
Workflow: auth-payments-dashboard
Path: .claude/plans/auth-payments-dashboard/

Created:
- PROJECT_SPEC.md (integration blueprint)
- MASTER.md (tracking document)
- state.json (execution state)
- 3 TODO docs

Execution Levels:
- Level 0: [auth]
- Level 1: [payments]
- Level 2: [dashboard]

To execute: /feature-orchestrator:executor auth-payments-dashboard
---END---
```

### Step 2: Execute

```
User: /feature-orchestrator:executor auth-payments-dashboard
```

The executor runs the Implementation → Review → Commit loop for each feature.

---

## Executor Flow Example

### Starting Execution

```
---EXECUTOR STATUS---
Workflow: auth-payments-dashboard
Loaded state from: .claude/plans/auth-payments-dashboard/state.json

Execution plan:
- Level 0: [auth] - STARTING
- Level 1: [payments]
- Level 2: [dashboard]

Starting feature: auth
Phase: Implementation
---END---
```

### Implementation Complete, Committing

```
---EXECUTOR STATUS---
Level: 0 (1/1 features)
Feature: auth
Phase: Implementation → Commit

Implementation complete:
- 15/15 checkboxes marked
- All interfaces exposed per PROJECT_SPEC

Creating commit...
---END---
```

### Level Complete, Integration Checkpoint

```
---EXECUTOR STATUS---
Level: 0 COMPLETE
Feature: auth (commit abc1234)

Running integration checkpoint verification for Level 0...
---END---
```

### Integration Verified, Next Level

```
---EXECUTOR STATUS---
Level: 0 Integration: VERIFIED
- UserContext exported from packages/auth/src/index.ts
- AuthMiddleware importable
- useAuth() returns correct shape

Proceeding to Level 1...
Feature: payments
Phase: Implementation
---END---
```

---

## Handling Blocked Features

If implementation keeps hitting issues after 3 fix cycles:

```
---EXECUTOR STATUS---
Feature: payments
Status: BLOCKED

Completed phases: Implementation (partial)
Remaining issues:
- Stripe webhook handler failing to parse events
- Missing environment variables for Stripe

Fix cycles used: 3/3

Options:
1. User resolves issues, then: /feature-orchestrator:executor --resume auth-payments-dashboard
2. Skip this feature, continue with next
3. Abort workflow

Awaiting input...
---END---
```

---

## Resume After Blocker

```
User: /feature-orchestrator:executor --resume auth-payments-dashboard
```

### Sense Check First

```
---EXECUTOR STATUS---
Phase: 0 - Sense Check
Loading: .claude/plans/auth-payments-dashboard/state.json

Completed features to verify: [auth]
Spawning: sense-check agent
---END---
```

### Sense Check Passes

```
---EXECUTOR STATUS---
Phase: 0 - Sense Check PASSED
- auth: no regressions

Resuming from:
- Level: 1
- Feature: payments (was blocked)
- Restarting implementation

Spawning: implementation agent for payments
---END---
```

---

## Parallel Execution Within Levels

When Level 0 has multiple independent features:

```
Levels:
- Level 0: [auth, analytics]  ← Both run in parallel
- Level 1: [payments]
```

```
---EXECUTOR STATUS---
Level: 0 (2 features - PARALLEL)
Starting: auth, analytics

Spawning 2 execution agents in parallel...
---END---
```

Each runs independently. Both must complete before Level 1 starts.

---

## Complete Session Example

### 1. User Plans

```
User: /feature-orchestrator:planner user auth with OAuth, payment processing with Stripe
```

```
---PLANNER COMPLETE---
Workflow: auth-payments

Execution Levels:
- Level 0: [user-auth-oauth]
- Level 1: [payment-processing-stripe] (depends on auth)

To execute: /feature-orchestrator:executor auth-payments
---END---
```

### 2. User Executes

```
User: /feature-orchestrator:executor auth-payments
```

```
---EXECUTOR STATUS---
Level: 0 (1/1 features)
Feature: user-auth-oauth
Phase: Implementation
---END---

[Implementation agent runs...]

---EXECUTOR STATUS---
Feature: user-auth-oauth
Phase: Commit
---END---

[Commit created]

---EXECUTOR STATUS---
Level: 0 COMPLETE
Feature: user-auth-oauth (commit abc1234)

Integration checkpoint: VERIFIED

Proceeding to Level 1...
Feature: payment-processing-stripe
Phase: Implementation
---END---

[... continues through Level 1 ...]

---EXECUTOR COMPLETE---
Workflow: auth-payments

All features complete:
| Feature | Commit |
|---------|--------|
| user-auth-oauth | abc1234 |
| payment-processing-stripe | def5678 |

Integration Status: VERIFIED
Total: 2 features, 2 commits

All changes committed locally.
---END---
```

---

## Tips

### When to Use Each Skill

| Situation | Skill |
|-----------|-------|
| Starting fresh with feature list | `feature-orchestrator:planner` then `executor` |
| Resuming after blocker | `feature-orchestrator:executor --resume` |
| Re-running execution (plans exist) | `feature-orchestrator:executor [slug]` |
| Just want plans, no execution | `feature-orchestrator:planner` only |

### Good Feature Descriptions
```
"User authentication with magic links and OAuth"
"Real-time notifications using websockets"
"Admin dashboard with user management"
```

### Vague (Will Prompt for Clarification)
```
"Better auth" → What specifically?
"Dashboard" → What data? What users?
"Fix the API" → Which endpoints?
```
