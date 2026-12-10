# `AGENTS.md`: Complete Study Notes, Best Practices & Templates

## 1. What Is `AGENTS.md` and Why Does It Exist?

`AGENTS.md` is a persistent Markdown instruction file that gives AI coding agents (like OpenCode, Claude Code, Cursor, etc.) project-specific rules, conventions, architecture pointers, and validation commands automatically—so you don't have to retype the same instructions at the start of every session.

* **Core Design Question:** Every line in `AGENTS.md` should answer:
  > *"What do I want to tell the agent every single time I start a new session?"*
* **Context Cost Awareness:** Root and global `AGENTS.md` files are injected into the system prompt at the start of **every session**. Every token inside them incurs a recurring cost and competes with your prompt for model attention—so `AGENTS.md` must stay concise, accurate, and high-signal.
* **Bootstrapping with `/init`:** Running `/init` inside OpenCode scans your repository and generates an initial `AGENTS.md` draft, which you should immediately audit and trim down to accurate commands and real project conventions.

---

## 2. How OpenCode Discovers, Loads & Combines `AGENTS.md`

OpenCode loads `AGENTS.md` files from three tiers and **combines (merges) all of them** into the model's context rather than overwriting one with another.

### Tier 1: Global Rules (`~/.config/opencode/AGENTS.md`)
* Applies to **all projects** on your machine.
* Best for personal workflow preferences (e.g., Git staging habits, commit message formatting, or self-updating rule reminders).
* **Always loaded** at session startup.

### Tier 2: Project Root & Parent Traversal (`./AGENTS.md`)
* When you start OpenCode in a working directory (for example, `~/projects/saas-app/packages/api/`), OpenCode walks **upward** from your current directory toward your home directory (`~`), stopping at the project root if the repository lives outside `~`.
* Every `AGENTS.md` found along that upward path (such as both `~/projects/saas-app/AGENTS.md` and `~/projects/saas-app/packages/api/AGENTS.md`) is loaded at session startup and combined with your global rules.

### Tier 3: Nested Subdirectory Rules (Dynamic / Lazy Loading)
In monorepos or multi-module projects, you can place specialized `AGENTS.md` files inside subdirectories:

```text
my-monorepo/
├── AGENTS.md                  # Loaded immediately at startup (repo-wide rules)
├── packages/
│   ├── api/
│   │   └── AGENTS.md          # Loaded ONLY when the agent reads/lists inside packages/api/
│   └── web/
│       └── AGENTS.md          # Loaded ONLY when the agent reads/lists inside packages/web/
```

* **How Discovery Works for Nested Files:**
  1. At startup, OpenCode loads only the global `AGENTS.md` and the `AGENTS.md` files from your launch directory up to the repo root.
  2. Subdirectory `AGENTS.md` files (like `packages/web/AGENTS.md`) stay out of context initially—saving tokens and avoiding irrelevant noise when working purely on backend code.
  3. The moment the agent successfully reads a file or lists a directory inside `packages/web/`, OpenCode dynamically injects `packages/web/AGENTS.md` into the session once and retains it for the remainder of that conversation.

---

## 3. `AGENTS.md` vs. `README.md` vs. Deep Docs

`AGENTS.md` and `README.md` serve different audiences and should reference each other instead of duplicating content.

| Content Type | `README.md` (Humans) | `AGENTS.md` (AI Agents) | Separate Docs (`docs/*.md`) |
| :--- | :---: | :---: | :---: |
| Project pitch, badges, screenshots, human onboarding | **Yes** | No | No |
| Local installation steps for human developers | **Yes** | No | No |
| Exact test, lint, type-check, and codegen commands | Optional | **Yes** | No |
| Coding style rules + `Good` / `Bad` code snippets | No | **Yes** | No |
| Directory map & architectural dependency boundaries | High-level | **Yes (brief)** | Deep details |
| Git branch naming, rebasing, and commit rules | No | **Yes** | No |
| Full API specs, language grammar, or long schemas | No | Link only | **Yes** |

---

## 4. Complete Example: Good Project & Subdirectory `AGENTS.md`

### A. Root `AGENTS.md` Example (Full-Stack SaaS Monorepo)

```markdown
# Project Instructions

## Repository Layout
- `packages/schema/` – Shared Zod/TypeScript domain types (no runtime dependencies)
- `packages/api/` – HTTP API, auth middleware, and billing webhooks
- `packages/web/` – Frontend React application
- `docs/architecture.md` – Detailed auth flow and subscription state machine diagrams

## Architecture & Dependencies
- Keep dependency direction strict: `schema` -> `api` and `schema` -> `web`.
- Never import `packages/api` internals directly into `packages/web`.
- After modifying `packages/schema/src/api.ts`, run `bun run generate:client` from `packages/web/`. Never hand-edit generated client files.

## Validation Commands
- Run targeted tests while iterating: `bun test <path/to/file.test.ts>` from the package directory (never run full suite from repo root).
- Type-check: `bun run typecheck` inside the modified package (`packages/api` or `packages/web`).
- Lint & format: `bunx biome check --write .`

## Code Style
- Prefer early returns over deeply nested `if`/`else` blocks.
- Avoid `any`; narrow unknown inputs with type guards or schema parsers.
- Use dot notation instead of unnecessary destructuring when context matters:
  ```ts
  // Good
  session.userId;
  session.expiresAt;

  // Bad
  const { userId, expiresAt } = session;
  ```

## Testing Rules
- Avoid mocking internal modules; test real functions with in-memory fixtures.
- Every bug fix must include a regression test reproducing the failure before the fix.
```

### B. Subdirectory `packages/api/AGENTS.md` Example (Loaded Dynamically)

```markdown
# API Package Rules (`packages/api`)

## Database & Migrations
- Schema definitions live in `packages/api/src/db/schema.ts`; migrations are in `packages/api/drizzle/`.
- Never modify an already-applied migration file; generate a new migration instead.

## Auth & Billing Handlers
- All protected routes must validate session expiry via `requireSession()` before accessing tenant resources.
- Webhook endpoints in `src/webhooks/` must verify raw request signatures before JSON parsing and check `processed_events` for idempotency.

## Error Handling
- Return structured domain errors via `ApiError.badRequest()` / `ApiError.unauthorized()`; never leak raw stack traces or SQL errors in HTTP responses.
```

---

## 5. Bad `AGENTS.md` Example & Anti-Patterns to Avoid

Below is an example of a **poorly written `AGENTS.md`** followed by why each mistake hurts agent performance:

```markdown
# BAD AGENTS.md EXAMPLE (DO NOT COPY)

You are a 10x rockstar developer. Always write clean, bug-free, production-ready code!

## Project Overview
Welcome to AcmeApp! Founded in 2024, AcmeApp helps teams collaborate seamlessly.
To get started as a developer:
1. Install Node 20 using nvm (`nvm install 20`).
2. Copy `.env.example` to `.env` and set `STRIPE_SECRET_KEY=sk_test_51abc123REALKEY`...
3. Run `npm test` to run all tests. (Note: we actually migrated to Vitest and pnpm last month!)

## File Tree
- `src/index.ts` - entry point
- `src/utils/date.ts` - formats dates
- `src/utils/string.ts` - trims strings
... [250 lines listing every file in the repo] ...

## Python & TypeScript Basics
- In TypeScript, use `const` for variables that are not reassigned and `let` for variables that are.
- Always write proper functions and handle errors cleanly.
```

### Why This Fails (Bad Practices Explained)

1. **Vague Cheerleading / Fluff:** Phrases like *"Write clean, bug-free code"* waste startup tokens on every turn without giving actionable criteria.
2. **Stale / Outdated Commands:** Listing `npm test` after migrating to `pnpm` or `vitest` actively misleads the agent into running broken commands—an outdated `AGENTS.md` is worse than no `AGENTS.md` at all.
3. **Hardcoded Secrets or Credentials:** `AGENTS.md` is committed to Git and injected into every LLM context window. Never put API keys, internal passwords, or private tokens inside it.
4. **Exhaustive File-by-File Listings:** Models navigate repositories quickly with `glob` and `grep`. A 250-line manual file tree burns context tokens and goes stale the moment files move. Keep directory overviews to 4–8 top-level folders.
5. **Re-Teaching Basic Programming:** Frontier LLMs already know `const` vs. `let` or basic syntax. Only document **project-specific** preferences where a sensible developer could reasonably choose two different patterns.
6. **Duplicating `README.md` or Full Specs:** Copy-pasting human onboarding prose or 500-line API specs into `AGENTS.md` bloats every session. Reference external docs (`docs/api.md`) so the agent reads them only when needed.

---

## 6. Maintenance Checklist: Things to Take Care Of

Keep your `AGENTS.md` healthy by following these rules:

* **Keep It Scoped & Concise:** Aim for crisp bullet points paired with 1–2 short `Good` / `Bad` code snippets per rule.
* **Update Immediately on Structural Changes:** Update `AGENTS.md` whenever you:
  * Rename core directories, database tables, or default Git branches.
  * Change test, build, lint, type-check, or code-generation commands.
  * Add or retire major dependencies or architectural boundaries.
  * Catch the agent repeating the same mistake across sessions.
* **Prune Obsolete Hand-Holding:** As models improve, periodically delete rules that models already follow naturally without prompting.
* **Separate Personal vs. Team Rules:**
  * Team conventions, commands, and architecture -> **Project `AGENTS.md`** (committed).
  * Personal Git habits, editor preferences, and self-update prompts -> **Global `~/.config/opencode/AGENTS.md`**.
* **Add a Self-Update Reminder in Your Global `AGENTS.md`:**
  ```markdown
  - When I ask you to undo an AI-written change and the mistake isn't obvious or already covered in AGENTS.md, suggest a concise AGENTS.md rule to prevent it in the future. Always ask permission before editing AGENTS.md.
  ```

---

## 7. Ready-to-Use `AGENTS.md` Templates for Different Purposes

### Template 1: Personal Global Rules (`~/.config/opencode/AGENTS.md`)

```markdown
# Global Personal Preferences

## Git & Review Hygiene
- Never stage, commit, push, or open a pull request unless I explicitly ask you to; leave changes unstaged for my review.
- When asked to push, create a short hyphenated feature branch (max 3 words, no `feat/` prefixes) off the default branch if not already on one.
- Write concise, single-sentence conventional commit messages.

## Communication & Safety
- Before modifying database schemas, auth middleware, or billing logic, briefly summarize the plan and edge cases.
- When I ask you to undo a change due to a non-obvious mistake, suggest an `AGENTS.md` update to prevent it next time (ask before editing).
```

### Template 2: Python Backend / CLI Service (`./AGENTS.md`)

```markdown
# Python Project Instructions

## Project Structure
- `src/<package>/` – Core application modules
- `tests/` – Pytest unit and integration tests
- `docs/spec.md` – Authoritative domain behavior and edge-case rules

## Validation Commands
- Run targeted tests: `uv run pytest tests/test_<module>.py -q`
- Format code: `uv run ruff format .`
- Lint code: `uv run ruff check .`
- Type-check: `uv run ty check`

## Coding & Testing Conventions
- Use explicit type annotations on all public function signatures.
- Keep business logic pure and decoupled from CLI/HTTP I/O so tests do not require mocks.
- Always add a regression test when fixing a bug, and run lint + type-check before finishing.
```

### Template 3: Frontend Web Application (`packages/web/AGENTS.md`)

```markdown
# Frontend Rules (`packages/web`)

## Structure & Data Fetching
- `src/components/` – Reusable UI primitives
- `src/features/` – Domain-specific views and state hooks
- Fetch server data exclusively through the typed client in `src/api/client.ts`; never call `fetch()` directly inside UI components.

## UI & Styling Conventions
- Reuse existing design tokens and components in `src/components/ui/` before creating new styles.
- Every async view must handle loading, empty, and error states explicitly.

## Verification
- Run component tests: `bun test src/features/<feature>`
- Type-check frontend: `bun run typecheck`
```

### Template 4: Compiler / Interpreter / Language Tooling (`./AGENTS.md`)

```markdown
# Language & Interpreter Instructions

## Architecture Pipeline
- `lexer/` – Tokenization and source line/column tracking
- `parser/` – Recursive-descent AST construction (keep one method per grammar rule)
- `evaluator/` – Runtime execution and environment scoping
- `docs/spec.md` – Language syntax, operator precedence, and runtime error contracts

## Error Reporting & Testing
- Syntax and runtime errors must include the exact line number and describe the unexpected token or invalid operand type.
- Run a sample program: `uv run main.py examples/<name>.slop`
- Run targeted test suite: `uv run pytest tests/test_<area>.py -q`
- Every fixed edge case (operator precedence, escape sequences, scoping) requires a dedicated regression test.
```
