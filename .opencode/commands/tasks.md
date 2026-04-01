---
description: Generate actionable task list from plan.md
agent: planner
subtask: true
---

# Tasks Command

Generate an executable task list from the implementation plan.

## Usage

```
/tasks [--spec SPEC_NUMBER] [--plan specs/XXX-feature/plan.md]
```

## Prerequisites

1. A `plan.md` file must exist in the feature directory
2. Read `plan.md` completely before proceeding

## Step 1: Locate the Plan

If `--plan` flag is provided, use that path.
Otherwise, look for `specs/*/plan.md` — if multiple exist, ask the user which one.

## Step 2: Read Related Documents

Read these files if they exist:
- `spec.md` — for requirements context
- `data-model.md` — for entity definitions
- `contracts/` directory — for API details

## Step 3: Analyze the Plan

Extract:
1. **Phases** — group tasks by implementation phase
2. **File changes** — map each change to a task
3. **Dependencies** — identify what must come first
4. **Parallelization opportunities** — tasks that can run simultaneously

## Step 4: Generate tasks.md

Using the template at `.opencode/structures/specs/TASKS_TEMPLATE.md`, generate `specs/{{FEATURE_NUMBER}}-{{BRANCH_NAME}}/tasks.md`.

**Task Granularity Rules:**
- Each task should be 2-5 minutes of work
- If a task would take >10 minutes, split it
- Tasks must be independently verifiable

**Parallelization Markers:**
- `[P]` — Parallelizable task (can run with other `[P]` tasks in same group)
- `[S]` — Sequential task (blocks next phase)
- `[G-N]` — Group number (tasks with same G-N are independent and can run together)

**Task Format per item:**
```
- [ ] **[T-X.X]** {{TASK_DESCRIPTION}}
  - File: `{{PATH}}`
  - Depends on: T-X.X (or "none" if first)
  - Verify: `{{HOW_TO_VERIFY_THIS_TASK}}`
  - ~{{ESTIMATED_MINUTES}}min
```

## Step 5: Verify Task List

After writing tasks.md:
1. Read it back
2. Check that no task has hidden dependencies
3. Check that parallel groups are correctly marked
4. Add verification commands for key tasks

## Output

Report:
1. Number of tasks created
2. Number of phases
3. Parallel groups identified
4. Estimated total time
5. First 3 tasks to execute

**Example output:**
```
✅ Generated task list for: User Authentication (feature #003)

Stats:
  - 12 tasks across 3 phases
  - 4 parallel groups (G-1, G-2, G-3, G-4)
  - Estimated: ~45 minutes total

Ready to execute:
  1. T-1.1: Add User entity to database schema
  2. T-1.2: Create auth service class
  3. T-1.3: Implement password hashing utility

Run tasks with: /implement --spec 003
```
