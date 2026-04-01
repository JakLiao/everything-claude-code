---
description: Create a structured feature specification (spec.md)
agent: spec-writer
subtask: true
---

# Specify Command

Create a structured feature specification for: $ARGUMENTS

## Prerequisites

1. Make sure you are in a git repository with a clean working tree
2. Identify the next feature number by checking existing `specs/` directories

## Step 1: Determine Feature Number

Look at the `specs/` directory structure:
- Count existing feature directories
- Next number = existing_count + 1 (zero-padded to 3 digits, e.g., 001, 002...)

## Step 2: Determine Branch Name

If not provided, derive branch name from the feature description:
- Lowercase, hyphen-separated
- Example: "user authentication" → `feat/user-authentication`

## Step 3: Create Branch

Create and switch to a new feature branch:
```bash
git checkout -b feat/{{BRANCH_NAME}}
```

## Step 4: Create Directory Structure

Create the feature directory:
```bash
mkdir -p specs/{{FEATURE_NUMBER}}-{{BRANCH_NAME}}/contracts
```

## Step 5: Generate spec.md

Using the template at `.opencode/structures/specs/SPEC_TEMPLATE.md`, generate `specs/{{FEATURE_NUMBER}}-{{BRANCH_NAME}}/spec.md`.

**Fill in ALL sections:**
- **1. Overview**: 1-paragraph summary + problem statement + 3-5 success criteria
- **2. User Stories**: At least 2-3 user stories (As a / I want / So that format)
  - Each story MUST have 3+ acceptance criteria
  - Each story SHOULD have 1-2 edge cases
- **3. Out of Scope**: Explicitly list what's NOT included
- **4. Constraints**: Technical, business, time constraints
- **5. Non-Functional Requirements**: Performance, availability, security, scalability
- **6. Dependencies**: External services, internal components
- **7. Open Questions**: Any unanswered questions (at minimum list 1-2)
- **8. Research Needed**: Topics that need investigation before planning
- **9. Related Specs**: Any related features or documents

**CRITICAL:**
- Focus on WHAT and WHY — NOT HOW
- Do NOT mention tech stack, framework choices, or implementation details in the spec
- Success criteria must be measurable (not vague like "works well")
- User stories must have concrete acceptance criteria

## Step 6: Generate Quickstart

Create `specs/{{FEATURE_NUMBER}}-{{BRANCH_NAME}}/quickstart.md`:
- 3-5 key validation scenarios
- How to manually verify the feature works
- Common failure modes and symptoms

## Step 7: Commit

```bash
git add specs/{{FEATURE_NUMBER}}-{{BRANCH_NAME}}/
git commit -m "feat(specs): add {{FEATURE_NUMBER}} {{FEATURE_NAME}} specification"
```

## Output

After completion, report:
1. Feature number and branch name
2. Location of spec.md
3. Key user stories created
4. Open questions that need answers before planning
5. Research topics needed

**Example output:**
```
✅ Created spec for: User Authentication (feature #003)

Branch: feat/user-authentication
Location: specs/003-user-authentication/spec.md

User Stories:
  US-001: As a user, I want to sign up with email/password
  US-002: As a user, I want to reset my password
  US-003: As a system, I want to enforce password strength

Open Questions:
  1. Do we support OAuth providers? (Google, GitHub?)
  2. What's the session token expiry policy?
  3. Do we need email verification?

Research Needed:
  - Password hashing algorithm (bcrypt vs argon2)
  - JWT vs session-based auth
  - Rate limiting strategy for auth endpoints

Ready for: /plan {{FEATURE_NAME}} [--spec specs/003-user-authentication/spec.md]
```
