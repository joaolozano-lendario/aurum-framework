---
id: STPL-XML-TASK-001
type: structural-template
title: "XML Executable Task Specification"
extracted_from:
  - FWK-20260203-004
  - ANAT-20260203-005
use_cases:
  - AI agent task definition
  - Structured prompting
  - Verifiable instructions
  - Multi-agent orchestration
complexity: 2
tags:
  - "#template"
  - "#xml-task"
  - "#structured-prompting"
---

# Template: XML Executable Task Specification

## Quando Usar

Use este template quando:
- Precisa instruir um agente AI com precisao
- A task precisa de verificacao automatica
- Quer eliminar ambiguidade nas instrucoes
- Trabalhando com multi-agent systems

## Estrutura Base

```xml
<task type="{TYPE}">
  <name>{TASK_NUMBER}: {ACTION_VERB} {OBJECT}</name>
  <files>{FILE_LIST}</files>
  <action>
    {DETAILED_INSTRUCTIONS}
    {WHAT_TO_AVOID_AND_WHY}
    {CONTEXT_AND_CONSTRAINTS}
  </action>
  <verify>{VERIFICATION_COMMAND_OR_CHECK}</verify>
  <done>{ACCEPTANCE_CRITERIA}</done>
</task>
```

## Slots Parametrizaveis

### TYPE Attribute
| Value | Meaning | Use When |
|-------|---------|----------|
| `auto` | Agent executes autonomously | Result is machine-verifiable |
| `checkpoint:human-verify` | Agent does, human checks | Subjective quality matters |
| `checkpoint:decision` | Agent prepares, human decides | Multiple valid options |

### NAME Element
```
Format: "Task {N}: {Verb} {Object} [with {Tool/Method}]"

GOOD:
- "Task 1: Create login endpoint with JWT"
- "Task 2: Refactor user service for testability"
- "Task 3: Add validation to signup form"

BAD:
- "Login stuff"
- "Fix the thing"
- "Make it work"
```

### FILES Element
```
Format: Comma-separated file paths

GOOD:
- "src/app/api/auth/login/route.ts"
- "src/components/LoginForm.tsx, src/hooks/useAuth.ts"

BAD:
- "the login files"
- "wherever needed"
```

### ACTION Element
```markdown
{What to do - specific implementation steps}

{What to avoid and WHY}
- Avoid X because Y
- Don't use Z, use W instead

{Context and constraints}
- Must work with existing A
- Should follow pattern from B
```

### VERIFY Element
```
Format: Machine-executable command or human check

GOOD (machine-verifiable):
- "curl -X POST localhost:3000/api/login returns 200"
- "npm test -- --grep 'login' passes"
- "TypeScript compiles with no errors"

GOOD (human-verifiable):
- "Login form displays correctly on mobile"
- "Error messages are user-friendly"

BAD:
- "Check if it works"
- "Looks good"
```

### DONE Element
```
Format: Measurable acceptance criteria

GOOD:
- "Valid credentials return cookie, invalid return 401"
- "All 5 test cases pass, coverage > 80%"
- "Page loads in < 2 seconds"

BAD:
- "It works"
- "Done when finished"
```

## Regras de Composicao

### Sizing Rules
- One task should fit in fresh context (< 30% of window)
- If task requires > 3 files, consider splitting
- If action is > 500 words, consider splitting

### Ordering Rules
- Independent tasks can run in parallel
- Dependent tasks must specify dependency
- Group related tasks in waves

### Verification Priority
```
1. Automated tests (highest confidence)
2. CLI commands with expected output
3. Type checking / linting
4. Human verification (last resort)
```

## Validacao

### Checklist Obrigatorio
- [ ] Name is action-oriented verb + object
- [ ] Files are explicit paths
- [ ] Action has what to do AND what to avoid
- [ ] Verify is executable or clearly human-checkable
- [ ] Done is measurable

### Checklist de Qualidade
- [ ] Type matches verification method
- [ ] Task fits in fresh context
- [ ] Dependencies are explicit
- [ ] No ambiguous language

## Exemplos

### Task Simples (auto)
```xml
<task type="auto">
  <name>Task 1: Create user registration endpoint</name>
  <files>src/app/api/auth/register/route.ts</files>
  <action>
    POST endpoint accepting {email, password, name}.
    Hash password with bcrypt (cost factor 12).
    Store in users table with created_at timestamp.
    Return 201 on success, 400 on validation error, 409 if email exists.

    Avoid: Using MD5 or SHA for passwords (not secure for auth).
    Avoid: Storing plain text passwords.

    Context: This is part of the auth system started in Phase 1.
    Must use the existing db connection from src/lib/db.ts.
  </action>
  <verify>curl -X POST localhost:3000/api/auth/register with valid data returns 201</verify>
  <done>New user appears in database with hashed password, returns 201 with user ID</done>
</task>
```

### Task com Human Verify
```xml
<task type="checkpoint:human-verify">
  <name>Task 2: Design login page UI</name>
  <files>src/app/login/page.tsx, src/components/LoginForm.tsx</files>
  <action>
    Create login page with:
    - Email input with validation
    - Password input with show/hide toggle
    - "Remember me" checkbox
    - "Forgot password" link
    - Submit button with loading state

    Follow design system in src/styles/theme.ts.
    Mobile-first, responsive breakpoints at 768px and 1024px.

    Avoid: Custom CSS outside of theme system.
    Avoid: Inline styles.
  </action>
  <verify>User inspects login page on desktop and mobile</verify>
  <done>Login page matches design system, is responsive, and accessible</done>
</task>
```

### Task com Decision
```xml
<task type="checkpoint:decision">
  <name>Task 3: Choose state management approach</name>
  <files>N/A - architecture decision</files>
  <action>
    Research and present 3 options for global state management:

    Option A: React Context + useReducer
    - Pros: No dependencies, built-in
    - Cons: Boilerplate, no devtools

    Option B: Zustand
    - Pros: Simple API, small bundle
    - Cons: Less ecosystem

    Option C: Redux Toolkit
    - Pros: Mature, great devtools
    - Cons: More boilerplate

    Present trade-offs for our use case (medium app, 2 devs).
  </action>
  <verify>User reviews options and selects one</verify>
  <done>Decision recorded in CONTEXT.md with rationale</done>
</task>
```

## Anti-Patterns

- **Vague names**: "Do the thing" vs "Create login endpoint"
- **Missing files**: "Wherever needed" vs explicit paths
- **No verify**: "Just check it" vs executable command
- **Huge tasks**: Should have split into smaller tasks
- **Generic XML tags**: Using `<section>` instead of semantic tags

## Conexoes

- Derivado de: [[ANAT-20260203-005]]
- Implementa: [[FWK-20260203-004]]
- Usado em: [[MTH-20260203-005]] (GSD Workflow)

---
*Template Estrutural STPL-XML-TASK-001*
*Derivado de anatomia ANAT-20260203-005*
