# Implementation Plan: {{FEATURE_NAME}}

> Generated from spec: `../spec.md`
> Version: 1.0.0
> Date: {{DATE}}

---

## 1. Overview

{{BRIEF_IMPLEMENTATION_SUMMARY}}

---

## 2. Architecture Changes

### Before
{{EXISTING_ARCHITECTURE_IF_APPLICABLE}}

### After
{{NEW_ARCHITECTURE_DESCRIPTION}}

### File Changes Summary

| Action | File | Purpose |
|--------|------|---------|
| {{CREATE/MODIFY/DELETE}} | {{PATH}} | {{PURPOSE}} |

---

## 3. Data Model

{{DATA_MODEL_DESCRIPTION}}

### Entity: {{ENTITY_NAME}}

```typescript
interface {{EntityName}} {
  id: string;              // UUID, primary key
  createdAt: Date;         // Auto-generated
  updatedAt: Date;         // Auto-updated
  {{FIELD}}: {{TYPE}};     // {{DESCRIPTION}}
}
```

### Relationships
{{RELATIONSHIP_DESCRIPTION}}

### Database Migrations
{{MIGRATION_DESCRIPTION}}

---

## 4. API Contracts

### REST Endpoints

#### {{METHOD}} {{PATH}}
**Description:** {{WHAT_IT_DOES}}

**Request:**
```typescript
// {{PATH}}Request
{
  {{FIELD}}: {{TYPE}};     // {{DESCRIPTION}} {{REQUIRED/OPTIONAL}}
}
```

**Response (200):**
```typescript
// {{PATH}}Response
{
  data: {
    {{FIELD}}: {{TYPE}};
  };
  meta?: {
    pagination?: {...};
  };
}
```

**Error Responses:**
| Status | Condition |
|--------|-----------|
| 400 | {{BAD_REQUEST_CONDITION}} |
| 401 | {{UNAUTHORIZED}} |
| 404 | {{NOT_FOUND}} |
| 500 | {{SERVER_ERROR}} |

### Events / Webhooks

| Event | Payload | Trigger |
|-------|---------|---------|
| {{EVENT_NAME}} | `{{PAYLOAD_STRUCTURE}}` | {{WHEN_FIRED}} |

---

## 5. Tech Stack Decisions

| Component | Choice | Rationale |
|-----------|--------|-----------|
| {{COMPONENT}} | {{CHOICE}} | {{WHY_THIS_CHOICE}} |

---

## 6. Security Considerations

- [ ] {{SECURITY_CONSIDERATION_1}}
- [ ] {{SECURITY_CONSIDERATION_2}}

---

## 7. Testing Strategy

### Unit Tests
- {{TEST_FILE_1}}: {{WHAT_IT_TESTS}}
- {{TEST_FILE_2}}: {{WHAT_IT_TESTS}}

### Integration Tests
- {{TEST_FILE}}: {{WHAT_IT_TESTS}}

### E2E Tests
- {{TEST_FILE}}: {{USER_JOURNEY}}

---

## 8. Rollout Plan

### Phase 1: {{PHASE_NAME}}
{{PHASE_DESCRIPTION}}

### Phase 2: {{PHASE_NAME}}
{{PHASE_DESCRIPTION}}

---

## 9. Monitoring & Observability

- {{METRIC_1}}: {{DESCRIPTION}}
- {{METRIC_2}}: {{DESCRIPTION}}

---

## 10. Open Questions (from spec)

| # | Question | Resolution |
|---|----------|------------|
| 1 | {{QUESTION}} | {{RESOLUTION_OR_STILL_OPEN}} |

---

## 11. Checklist

- [ ] {{TASK_1}}
- [ ] {{TASK_2}}
