# Claude Code Prompts — Battle-Tested Guide

A comprehensive collection of copy-paste-ready prompts for Claude Code, organized by workflow. These leverage Claude Code's strengths: full codebase access, multi-file editing, command execution, and iterative reasoning.

> **Pro tips from the community:**
> - Start fresh conversations for new tasks (context is like milk — best served fresh)
> - Break big problems into steps; don't ask for everything at once
> - Use handoff documents between sessions: *"Write HANDOFF.md with what you tried, what worked, what didn't"*
> - Let Claude verify its own work: *"Double check every claim and make a table of what you verified"*
> - Use spec-driven development: expectations → requirements → design → tasks

---

## 1. General Coding

### Understand a Codebase
```
Read the project structure and key files. Give me a 2-paragraph summary of:
- What this project does
- How it's architected (main patterns, entry points, data flow)
- Key dependencies and why they're used
```

### Explain Complex Code
```
Read [file path] and explain the [function/class name] in plain English.
What's the intent, what are the edge cases, and where might it break?
```

### Refactor for Readability
```
Refactor [file path] to improve readability without changing behavior.
Apply: extract functions for repeated logic, rename unclear variables,
remove dead code. Run existing tests after to confirm nothing broke.
```

### Debug from Error Message
```
I'm getting this error:
[paste error/stack trace]

Trace through the codebase to find the root cause. Check the relevant
files, identify the bug, fix it, and run tests to verify.
```

### Write Tests for Untested Code
```
Look at [file/module path]. Write comprehensive tests covering:
- Happy path
- Edge cases (empty input, null, boundary values)
- Error handling paths
Run the tests and fix any failures.
```

### Add Type Safety
```
Add TypeScript types/interfaces to [file path]. Infer types from usage
patterns in the codebase. Don't use `any` — create proper types.
Run tsc to verify no errors.
```

### Performance Audit
```
Analyze [file/module] for performance issues. Look for:
- O(n²) or worse algorithms
- Unnecessary re-renders/recomputations
- Missing memoization
- N+1 query patterns
Suggest concrete fixes with code.
```

### Generate Documentation
```
Read the public API of [module/file]. Generate JSDoc/docstring comments
for every exported function/class. Include param types, return types,
and a one-line description. Don't document internals.
```

---

## 2. Web Apps (React / Next.js / Frontend)

### Scaffold a Feature
```
Create a new feature: [describe feature]. 
- Add a new page/route at [path]
- Create components in [components dir] following existing patterns
- Add API route if needed
- Follow the project's existing patterns for state management, styling, and file structure
- Wire up navigation
```

### Convert to Server Components (Next.js App Router)
```
Analyze [file path]. Determine if it can be a React Server Component.
If it uses hooks, interactivity, or browser APIs → keep as 'use client'.
Otherwise convert to RSC, move data fetching to the component level,
and remove unnecessary client-side state.
```

### Build a Form with Validation
```
Create a form component for [describe purpose] at [path].
Use [react-hook-form/formik/native] with [zod/yup] validation.
Include: field validation, error messages, loading state, success/error
toast, and accessibility (labels, aria attributes). Match existing
styling patterns in the project.
```

### Responsive CSS / Styling Fix
```
The [component/page] looks broken on mobile (< 768px). 
Read the component and its styles. Fix the responsive layout.
Use the project's existing approach (Tailwind/CSS modules/styled-components).
Ensure it works at 320px, 768px, and 1024px+ breakpoints.
```

### API Route + Frontend Integration
```
Create a REST API endpoint at [route] that [describe what it does].
- Add input validation with zod
- Add proper error handling (400/401/404/500)
- Create a typed fetch wrapper or hook on the frontend
- Handle loading, error, and success states in the UI
```

### Optimize Bundle Size
```
Analyze the project for bundle size issues:
- Check for heavy imports that could be lazy-loaded
- Find components that should use dynamic imports
- Identify unused dependencies in package.json
- Look for barrel file imports pulling in too much
List findings with concrete fixes.
```

### Accessibility Audit
```
Audit [component/page] for accessibility issues:
- Missing alt text, labels, ARIA attributes
- Keyboard navigation gaps
- Color contrast issues
- Focus management problems
Fix all issues found. Reference WCAG 2.1 AA.
```

---

## 3. Unity (C# / Game Development)

### Create a Game Mechanic
```
Create a C# MonoBehaviour script for [describe mechanic, e.g., "double jump
with coyote time"]. Include:
- Serialized fields for tuning in Inspector
- Input handling via the new Input System
- Physics-based movement using Rigidbody
- Clear comments explaining the game feel parameters
Place in Assets/Scripts/[appropriate folder].
```

### Optimize Performance
```
Review [script path] for performance issues common in Unity:
- Allocations in Update/FixedUpdate (string concat, LINQ, new lists)
- GetComponent calls that should be cached
- Camera.main usage (should cache)
- Unnecessary Find/FindObjectOfType calls
- Physics queries that could use NonAlloc variants
Fix all issues found.
```

### Custom Editor Tool
```
Create a custom Editor window/inspector for [describe purpose].
Use UIToolkit (preferred) or IMGUI. Include:
- [describe fields/buttons needed]
- Undo support (Undo.RecordObject)
- SerializedProperty for proper dirty flagging
- Place in Assets/Editor/
```

### Shader / Visual Effect
```
Write a [URP/HDRP/Built-in] shader for [describe effect, e.g.,
"dissolve effect with edge glow"]. Use Shader Graph if appropriate,
otherwise write HLSL. Include:
- Material properties exposed to Inspector
- Performance notes (target mobile/desktop)
- Example usage in a C# script that controls the effect
```

### ScriptableObject Data Architecture
```
Design a ScriptableObject-based data system for [e.g., "inventory items",
"enemy stats", "dialogue"]. Create:
- The SO definition with all needed fields
- An editor script for easy authoring
- A runtime manager that loads and queries the data
- Example usage showing how game systems consume it
Follow Unity best practices for asset-based architecture.
```

### State Machine
```
Create a clean finite state machine for [e.g., "enemy AI", "player states"].
- Base State class with Enter/Execute/Exit
- State machine controller as MonoBehaviour
- [List specific states needed]
- Transition conditions
- Debug visualization (Gizmos or logs)
No third-party dependencies.
```

---

## 4. Node.js Backend

### REST API Endpoint (Express/Fastify)
```
Create a new REST endpoint: [METHOD] [route] that [describe purpose].
Include:
- Request validation (zod/joi schema)
- Auth middleware check
- Service layer logic (don't put business logic in controller)
- Proper HTTP status codes and error responses
- TypeScript types for request/response
Follow the existing project patterns for file organization.
```

### Database Query with ORM
```
Write a [Prisma/Drizzle/Knex/Sequelize] query for: [describe what data
you need]. Include:
- Proper relations/joins
- Pagination (cursor-based preferred)
- Filtering and sorting
- Index suggestions for performance
- A migration if schema changes are needed
```

### Authentication Flow
```
Implement [JWT/session/OAuth] authentication:
- Login endpoint with credential validation
- Token generation and refresh flow
- Auth middleware that protects routes
- Password hashing with bcrypt/argon2
- Rate limiting on auth endpoints
- Proper error messages (don't leak user existence)
Follow OWASP guidelines.
```

### Background Job / Queue
```
Set up a background job system for [describe task, e.g., "sending emails",
"processing uploads"]. Using [BullMQ/Agenda/custom]:
- Job producer (enqueue from API route)
- Job consumer/worker with retry logic
- Error handling and dead letter queue
- Logging and monitoring hooks
- Graceful shutdown handling
```

### GraphQL Schema + Resolvers
```
Create a GraphQL [query/mutation/subscription] for [describe].
- Type definitions
- Resolver with data loader for N+1 prevention
- Input validation
- Auth check in resolver
- Error handling that returns proper GraphQL errors
Follow existing schema patterns in the project.
```

### Middleware Pipeline
```
Create middleware for [describe: logging, CORS, rate limiting, etc.].
- Proper next() handling and error propagation
- TypeScript types extending Request if needed
- Unit tests for the middleware
- Add to the middleware chain in the right order
Document what it does and why in a comment header.
```

### Database Migration
```
I need to [describe schema change: add column, create table, rename field].
- Write the migration (up and down)
- Update the ORM model/schema
- Update any affected queries/services
- Update TypeScript types
- Run the migration and verify
```

---

## 5. Code Review

### Full PR Review
```
Review the changes in this PR (diff or list of changed files).
For each file, check:
1. Logic errors or bugs
2. Edge cases not handled
3. Security issues (injection, auth bypass, data exposure)
4. Performance concerns
5. Code style consistency with the rest of the codebase
6. Missing tests for new logic
Format as a review with file:line references and severity (critical/warning/nit).
```

### Security-Focused Review
```
Audit [file/directory] for security vulnerabilities:
- SQL/NoSQL injection
- XSS (stored, reflected, DOM-based)
- CSRF protection
- Auth/authz bypass
- Sensitive data in logs or responses
- Insecure deserialization
- Dependency vulnerabilities (check package.json/lock)
Rate each finding by severity and provide fixes.
```

### Find Bugs Before They Ship
```
Read [file/module]. Act as a QA engineer trying to break this code.
Find:
- Race conditions
- Null/undefined access paths
- Off-by-one errors
- Resource leaks (unclosed connections, streams, listeners)
- Unhandled promise rejections
- State inconsistencies
For each bug, show the trigger scenario and the fix.
```

### Architecture Review
```
Analyze the project structure and key modules. Evaluate:
- Separation of concerns (is business logic leaking into controllers/UI?)
- Dependency direction (do inner layers depend on outer?)
- Circular dependencies
- God classes/files that do too much
- Missing abstractions
Provide specific refactoring suggestions with file paths.
```

### Dependency Audit
```
Analyze package.json (and lock file if available):
- Any packages with known CVEs? Run `npm audit` or `pnpm audit`.
- Unused dependencies (not imported anywhere)?
- Outdated packages that are 2+ major versions behind?
- Packages that could be replaced with native APIs?
Provide a prioritized action list.
```

---

## 6. Reusable Patterns & Meta-Prompts

### The Spec-Driven Prompt (use before any big feature)
```
Before writing any code, create a technical spec for [feature]:
1. Requirements (what it must do, user-facing behavior)
2. Technical design (components, data flow, API contracts)
3. Task breakdown (ordered, small enough to implement one at a time)
4. Edge cases and error handling strategy
5. Testing strategy
Write this to SPEC.md. Do NOT write code yet.
```

### The Handoff Document (end of session)
```
Write HANDOFF.md summarizing this session:
- What was the goal
- What was accomplished
- What's left to do (with specific file paths and details)
- What was tried but didn't work (and why)
- Key decisions made
A fresh Claude session should be able to pick this up with no other context.
```

### The Self-Verification Prompt
```
Now double-check everything you just did:
1. Re-read every file you changed
2. Run all tests
3. Check for console.log/debug statements left behind
4. Verify no TODO comments without tickets
5. Confirm the feature works end-to-end
Make a checklist of what you verified and any issues found.
```

### The Pattern Extractor
```
Look at [file A] and [file B]. They follow a similar pattern.
Extract the common pattern into a reusable [util/hook/base class/template].
Refactor both files to use it. Make sure tests still pass.
```

### The Migration Prompt (framework/library upgrade)
```
Migrate [file/module/project] from [old thing] to [new thing].
e.g., "React class components to hooks", "Express to Fastify",
"JavaScript to TypeScript", "REST to GraphQL"
- Don't change behavior, only the implementation
- Run tests after each file migration
- Commit after each logical chunk
```

### The "Teach Me" Prompt
```
I'm about to work on [area/feature]. Before we start, explain:
- How [relevant part of codebase] currently works
- What patterns/conventions this project uses for [this type of thing]
- What files I'll likely need to touch
- Gotchas or tech debt I should know about
Be specific to THIS codebase, not generic advice.
```

### The Cleanup Sweep
```
Scan the entire project for:
- Dead code (unused exports, unreachable branches)
- Console.log / debug statements
- Commented-out code blocks
- Inconsistent naming conventions
- Files over 300 lines that should be split
List everything found with file:line. Fix the obvious ones,
flag the ones that need human judgment.
```

### The Git Workflow Prompt
```
Look at my staged/unstaged changes. Create well-structured commits:
- Group related changes into logical commits
- Write conventional commit messages (feat/fix/refactor/docs/chore)
- Each commit should leave the project in a working state
Don't push — let me review first.
```

---

## Bonus: CLAUDE.md Starter Template

Put this in your project root so every Claude Code session starts with context:

```markdown
# CLAUDE.md

## Project
[One-line description]

## Stack
- Language: TypeScript
- Framework: [Next.js / Express / Unity]
- Database: [PostgreSQL / MongoDB / etc.]
- Key libraries: [list them]

## Conventions
- Use [naming convention] for files/functions
- Tests go in __tests__/ next to source files
- API routes follow RESTful conventions
- Commits use conventional commit format

## Architecture
[2-3 sentences on how the app is structured]

## Before writing code
- Read relevant existing code first
- Follow patterns already established in the codebase
- Run tests after changes: `npm test`
- Run lint: `npm run lint`

## Don'ts
- Don't add new dependencies without asking
- Don't modify [critical file/config] without explicit approval
- Don't use `any` in TypeScript
```

---

*Compiled from Anthropic's official best practices, community tips (r/ClaudeCode, r/ClaudeAI), and real-world usage patterns. Last updated: Feb 2026.*
