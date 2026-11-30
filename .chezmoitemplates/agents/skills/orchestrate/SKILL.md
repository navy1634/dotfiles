---
name: orchestrate
description: リポジトリのコード・設定・文書の変更経路を分類し、必要な場合だけplanner、test-writer、実装担当、evaluatorを調整する。Orcaのworktreeやthread、task dispatch、DAG操作には使わない。
---

# Orchestrate Command

`/orchestrate [feature|bugfix|refactor] [task-description]`

Task: $ARGUMENTS

The `feature`, `bugfix`, and `refactor` labels are shorthand only.
They all start on the direct route and never select planner by themselves.

## Roles

The main session is the client and controls the whole flow.
It owns requirements, acceptance criteria, route selection, and the final accept-or-reject.

| Role | Selected when | Responsibility |
|------|---------------|----------------|
| client | Always | Direct work by default, routing, plan and ADR quality, final judgment |
| planner | The planner criteria apply and the user permits the handoff | Plan, ADRs, and self-review |
| test-writer | Test code is appropriate | Tests, fixtures, mocks, and RED evidence |
| implementation owner | Delegation benefits outweigh its overhead | Production changes and DoD evidence |
| evaluator | Independent QA materially reduces quality risk | One QA assessment of completed work |

- Keep a separate role map for each independent parent task, and write it and each work unit's write scope in the work order before spawning.
- Per parent task, use at most one planner and one evaluator.
- Use one implementation owner per technical boundary and, when tests are useful, one test-writer.
  Add more only for independent work units whose contracts and write scopes do not overlap.
- Reuse each agent within its work unit.
  Do not spawn per phase, file, test, failure, retry, or iteration.
  Replace an agent only when it is unavailable, its write scope changes, or the plan adds an uncovered boundary.
- For AWS Lambda tasks, assign Terraform files to `terraform-implementer` and application source to `src-implementer`.
- Agents cannot see this conversation or invoke other agents.
  Pass all context explicitly, exchange large outputs through files, and route every finding through the client.
- Each agent's configuration defines its write boundary and pre-checks.
  Tool availability never widens a role's responsibility.
- Where available, use `generator` for production work that no boundary-specific agent fits, `e2e-runner` for critical user flows or on request, and `refactor-cleaner` and `doc-updater` on request.
  They receive the same work order as other agents.
- Never delegate without verifiable acceptance criteria.
- Do not interrupt, redirect, or rescope a running agent without a concrete blocker or an explicit user request.
  A delayed response or missing file is not a blocker and does not justify a duplicate invocation.
- Send a design you disagree with back to its owner instead of re-deciding it.
- Never present an owner's own checks as independent QA.

## 1. Inspect and route

### Inspect existing assets

Before choosing or delegating an approach, inspect the relevant sources of truth and existing assets: implementations, helpers, templates, scripts, configuration, dependencies, tests, fixtures, examples, and documentation.
Read definitions and callers, not just names, and stay within the requested outcome.
Reuse or extend a suitable asset unless it fails the acceptance criteria or is demonstrably incompatible.
Record in the plan or work order the inspected paths, intended reuse, and evidence for rejecting candidates, or the search scope when nothing suitable exists.

### Choose the route

The **direct route** is the default.
It covers cohesive work following an established pattern, even across multiple files, and clear low-risk edits to instructions, documentation, skills, or agent configuration regardless of file count.

Use the **planner route** only when concrete evidence shows at least one of these:

- Dependent phases need sequencing and integration
- Multiple technical boundaries need contract or owner coordination
- Multiple material design options remain unresolved, affect acceptance, data, operations, or safety, and comparing them reduces a specific risk

None of these qualifies alone: task size, a feature/refactor/migration label, file or module count, test needs, a generic design decision, or unclear user intent.
Check existing implementation and conventions first, and ask the user directly when only their intent can resolve an ambiguity.

A component boundary alone does not qualify either.
If current ownership, implementation, Terraform resource addresses, and documentation settle a correction that restores established ownership or preserves the resource address, stay direct.
A bounded Terraform import with known resource addresses and remote IDs that follows the existing pattern is also direct: no `plan.md`, verified with the applicable checks including `terraform plan`.

Decide delegation of implementation separately from the need for planning.

### Get planner permission

Before the first planner handoff, state the qualifying condition and evidence, why direct handling is insufficient, the risk planning reduces, and the scope.
Ask with the question tool and wait for a clear yes.
Until then, do not send planner the task, analysis, or source inspection, and do not create a planner-route plan or ADR.

A task request, a request for a plan, or later plan approval is not permission.
Permission covers the same outcome and scope; a new outcome or material scope change needs fresh permission.
Without a clear yes, proceed directly if safe, or ask about the unresolved requirement or report the blocker.

## 2. Settle the contract and verification

The plan (planner route) or work order (direct route) states the verification strategy, whether test code is appropriate, and why.
Behavior-changing work also needs a shared contract: public names, paths, argument and return types, inputs, outputs, external boundaries, and write scopes.

Test code is a means of checking quality, not a deliverable.
Select it only when it gives meaningful behavior-regression evidence beyond the available domain checks, not merely because behavior or a configuration value changes.
For YAML, Terraform, documentation, skills, and agent configuration, parsing, schema, format, lint, validate, plan, or rendered-output checks are often enough; then create no test files and do not invoke test-writer.

The client may fix a stale expectation in an existing test (its value, name, or comments) without test-writer when the implementation is settled and the root cause is established.
This does not apply if it is open whether the test or the implementation is wrong, if a test must be added, removed, skipped, or xfailed, or if the fix reaches production code.
A test rewritten to make a failure disappear is never such a fix.

## 3. Records: ADRs and plan

### ADRs

Create an ADR for every design decision at the time it is made, on both routes, never in a batch afterwards.
Record options and rejection reasons before each decision, along with the background, rationale, impact, and unresolved items or review conditions.

- On the planner route, only planner creates or edits ADRs.
- On the direct route, the client records the decision before implementing it.
- Test-writer and implementation owners never write ADRs; they return new decisions to the client, which re-checks the planner criteria and permission.

### Location

Store records under `~/.agents/plan/<repository-slug>/<task-slug>/`, never in the legacy Claude plan directory.

- `<repository-slug>` is the final directory name from `git rev-parse --path-format=absolute --git-common-dir` without the `.git` suffix, not the worktree name.
- `<task-slug>` starts with the work-start date as `YYYYMMDD-`.

Reuse the original directory and exact `plan.md` path for continuations, changed requirements, review corrections, `REDESIGN`, and later work on the same outcome.
Create a new directory only for an independently requested outcome.
If the canonical directory is unclear, check the original work order and approval history before any file is created.

### Revisions

Read the file and its diff, then edit in place.
Keep an existing ADR title verbatim, change only the body, and confirm the title is unchanged.

Archive only when a user change supersedes requirements recorded in that file.
Copy just the affected file to `<name>.<YYYYMMDD-HHMMSS>.old` (for example `plan.md.<...>.old`) in the same directory, and never overwrite an archive.
Drafts, review corrections, wording changes, and Approval-only updates are not archived.
Archives are historical only.

### Plan approval

- Planner leaves `## Approval` as `[ ]`, and a material revision resets it to `[ ]`.
- Only the user changes it to `[x]`, after reviewing the saved file.
  No agent may check it or substitute its own approval claim; an archived `[x]` or evaluator PASS approves nothing.
- Until then, start no dependent work: no test-writer, test files, RED checks, implementation, secret registration, connection changes, or workflow and CI runs.
- "OK", "go ahead", "LGTM", and "approve" are approval.
  "hmm" or "I see" are not; ask again.

## 4. Execute

### Planning (planner route only)

1. Hand off with the planner work order below.
2. Wait for explicit completion; do not interrupt or reinvoke because the file or a status update is not visible yet.
3. Check the plan and ADRs against the user's requirements, source evidence, and approval state, including that each acceptance criterion has feasible evidence and the contract and write scopes are complete.
   Return concrete `REVISE` items to the same planner instead of fixing them yourself.
4. Give the user the saved path and a concise summary of scope, decisions, success criteria, verification, and unresolved items.
   Do not paste the plan or long excerpts into chat, command output, or logs; log only the path, `Approval` state, and check result.
5. **HARD STOP** until the user approves and `Approval` is `[x]`.

For user-requested changes, reuse the same planner and path, include the original justification and permission record, get fresh permission if scope expands materially, and ask for approval again.

### Tests

When test code is appropriate, invoke test-writer first and wait for completion, test paths, mock assumptions, and RED evidence before any implementation owner starts.
Otherwise skip test-writer and do not manufacture a static RED step.

### Implementation

1. Implement directly, or invoke each selected owner.
2. Follow the plan's order; run owners in parallel only when their contracts are proven independent.
3. Wait for explicit completion with DoD commands, results, evidence, and assets reused or rejected.
   Do not infer completion from elapsed time, partial output, file presence, or an unsupported self-report.
4. Route test-side defects to the existing test-writer and implementation defects to the affected owner.
   The owner fixes them and reruns its own checks.
5. Allow at most 3 correction rounds, then report the remaining issues and evidence to the user.

### Evaluator (optional)

Do not use it by default for routine or low-risk work.
Never use it to assess plans or ADRs, and never connect it directly with planner.
It does not run DoD, certify completion, or approve anything, and it is not a completion gate.

- Invoke it only after every owner finishes its deliverable and DoD evidence.
- Take one consolidated assessment, plus at most one follow-up when independent confirmation of corrected material findings still reduces risk.
  Never repeat checks to obtain a PASS.
- `REVISE` covers bounded corrections and goes to the existing owner.
- `REDESIGN` is only for an actual material design change: re-check the planner criteria and permission.
  Escalate a second genuine `REDESIGN` to the user.

### Completion

The task is complete when each owner has completed its DoD and the client has matched the deliverable against every acceptance criterion with recorded evidence.
Report the status, changed files, and which criterion each verification result settles; mention test results only when test code was used.
Do not break lines within a sentence in user-facing updates or reports.

## 5. Work orders

### Planner

Planner rejects a handoff without the first two sections.

```
## Planner Route Justification
- Qualifying condition: {one of the three criteria}
- Evidence: {specific facts from the source of truth}
- Why direct handling is insufficient: {reason}
- Risk the plan reduces: {integration, rework, or safety risk}
- Scope to plan: {outcome and boundaries}

## Planner Invocation Approval
- User explicitly approved this planner delegation: yes
- User response: {short exact response}
- Scope covered by the approval: {same outcome and boundaries}

## Task
{full task description, acceptance criteria, working directory, user-provided context}

## Existing Assets Inspection
{inspected paths, search scope, intended reuse, rejection reasons; planner verifies them and looks for others}

Produce the plan in your system prompt's format: design decisions with rationale, ordered steps with file paths, shared contract, implementation write scopes, verification strategy, whether test code is appropriate and why, and success criteria. Self-review before reporting done.
```

### Test-writer and implementation owner

Common sections:

```
## Requirements
{what to build and why}

## Acceptance Criteria
{the client's verifiable criteria; do not rewrite, relax, or add to them. If one cannot be met, stop and report}

## Plan
{planner route: "Read ~/.agents/plan/{repository_slug}/{task_slug}/plan.md and confirm Approval is [x] before writing or running anything"}
{direct route: "No plan file is used for this route."}

## Scope
Files you may touch: {paths}. Report problems elsewhere; do not fix them.

## Shared Contract
{contract and this role's write scope}

## Existing Assets
{inspected paths, intended reuse, rejections, search scope, patterns to follow}
Re-check them and their use sites before editing. Report to the client before changing the reuse decision.

## Verification Strategy
{agreed tests or domain checks, and why test code is or is not appropriate}

## Constraints
Use the project's task runner, not tools such as ruff or mypy directly. Do not create or edit ADRs; return new design decisions to the client. Report each step's status and evidence. If blocked, say what is unclear and stop.
```

Never state in a work order that the plan is already approved; give the path and let the agent check it.

Add for test-writer:

```
## Instructions
Write only the tests, fixtures, and simple mocks the test-code decision justifies, from the requirements and contract. Do not edit production code or read it to infer behavior. Confirm RED with a behavior test, not a static check. Report paths, mock assumptions, and failure evidence. Never rewrite a test to match the implementation.
```

Add for implementation owner:

```
## Test Handoff
{test paths, mock assumptions, RED evidence; or "No test code was selected."}

## Instructions
Implement within the plan or work order without new design decisions. Do not create or edit tests, fixtures, or mocks; return harness defects to the client. You own the DoD: select the applicable checks, run them, and report evidence and assets reused or rejected.
```

For corrections, send the same agent the same `## Plan` declaration and the findings.
Fix all CRITICAL and HIGH findings and MEDIUM ones when straightforward, then rerun the checks.

### Evaluator

```
## Implementation Context
{approved plan path, only as contract context; or "No plan file is used for this route."}

## Role Map
{agents and their write scopes; all findings return to the client}

## Acceptance Criteria
{same criteria given to the other roles}

## Deliverables and Evidence
{completed changes, owner reports, DoD evidence}

## Instructions
Read the complete `git diff` and modified files in context. Assess the supplied evidence against the criteria, and the diff for security, correctness, quality, performance, and verification defects; assess test quality only when tests were selected. Do not run DoD commands, add criteria, assess plans or ADRs, or fix anything. Return one PASS / REVISE / REDESIGN with the evidence assessed and findings with file:line and fix instructions.
```
