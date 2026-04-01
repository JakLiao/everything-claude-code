# Task List: {{FEATURE_NAME}}

> Generated from plan: `../plan.md`
> Date: {{DATE}}

---

## How to Read This File

- `[P]` = Parallelizable (can run simultaneously with other `[P]` tasks)
- `[S]` = Sequential (must wait for previous phase to complete)
- `[G-N]` = Parallel group number (tasks with same G-N can run together)

---

## Phase 1: {{PHASE_NAME}}

### G-1: Foundation Setup

- [ ] **[T-1.1]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

- [ ] **[T-1.2]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

### G-2: Core Implementation

- [ ] **[T-1.3]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-1.1
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

- [ ] **[T-1.4]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-1.2
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

---

## Phase 2: {{PHASE_NAME}}

### G-3: Feature Logic

- [ ] **[T-2.1]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-1.3
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

- [ ] **[T-2.2]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-1.4
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

### G-4: Integration

- [ ] **[T-2.3]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-2.1, T-2.2
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

---

## Phase 3: {{PHASE_NAME}}

### G-5: Testing & Polish

- [ ] **[T-3.1]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-2.3
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

- [ ] **[T-3.2]** {{TASK_DESCRIPTION}}
  - File: `{{FILE_PATH}}`
  - Depends on: T-2.3
  - Verify: `{{HOW_TO_VERIFY}}`
  - ~{{ESTIMATED_MINUTES}}min

---

## Verification

Run the following to verify the implementation is complete:

```bash
{{VERIFICATION_COMMAND}}
```

Expected output: {{EXPECTED_OUTPUT}}

---

## Completion Checklist

- [ ] All `[P]` tasks in a group completed before moving to `[S]` task
- [ ] All tests passing
- [ ] Code coverage >= 80%
- [ ] No TypeScript errors
- [ ] No lint errors
