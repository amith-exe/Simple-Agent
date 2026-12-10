# OpenCode Skills (`SKILL.md`), Custom Commands & Workflow Automation: Study Notes

## 1. What Is a Skill and Why Does It Exist?

A **skill** is a reusable, on-demand prompt package (a directory containing a `SKILL.md` file plus optional helper scripts or reference files) that teaches an AI coding agent how to execute a repeatable workflow.

### The Problem Skills Solve
* **Retyping long prompts every time** is tedious, error-prone, and wastes developer effort.
* **Stuffing every workflow into `AGENTS.md`** bloats the system prompt in *every* session—costing tokens and competing for attention even when you aren't running that workflow.
* **Skills sit in the middle:** OpenCode advertises available skill names and descriptions to the model, and loads the full `SKILL.md` instructions **only when needed** (either automatically via the native `skill` tool or manually when you invoke `@<skill-name>`).

### Two High-Value Categories of Skills
1. **Team / Project-Specific Skills:** Workflows tailored to your repository (e.g., running your exact local CI validation pipeline, connecting safely to a staging/production database in read-only mode, or drafting PRs in your team's format).
2. **Library / Product Skills:** Instructions shipped alongside an SDK, framework, or API so agents use current conventions rather than outdated training patterns.

---

## 2. Where Skills Live & How OpenCode Discovers Them

Skills are stored in named directories containing a `SKILL.md` file:

* **Project-scoped skills (shared with your team via Git):**
  * `.agents/skills/<skill-id>/SKILL.md` *(cross-agent standard recognized by OpenCode, Claude Code, and other tools)*
  * `.opencode/skills/<skill-id>/SKILL.md` *(OpenCode native path)*
  * `.claude/skills/<skill-id>/SKILL.md` *(also discovered for compatibility)*
* **Global personal skills (available across all your projects):**
  * `~/.agents/skills/<skill-id>/SKILL.md` (or `~/.config/opencode/skills/<skill-id>/SKILL.md`)

> **Naming Convention Rule:** The **directory name** determines the skill's `@<skill-id>` handle; the YAML `name:` field inside `SKILL.md` is a display label. Always keep the directory name and frontmatter `name` identical to avoid confusion.

### Supporting Assets Inside a Skill Directory
A skill folder can bundle extra files alongside `SKILL.md`:
```text
.agents/skills/db-readonly/
├── SKILL.md           # Main instructions & YAML frontmatter
├── query_helper.py    # Optional read-only query wrapper script
└── schema_notes.md    # Optional table reference loaded only when needed
```

### How to Invoke Skills
1. **Manual invocation (`@<skill-id>`):** Type `@validate` or `@pull-request` in the OpenCode prompt box to inject the skill's Markdown body into the conversation (you can include extra instructions in the same prompt).
2. **Browse with `/skills`:** Run `/skills` in the TUI to search and select from all discovered skills.
3. **Automatic invocation (`skill` tool):** OpenCode exposes skills to the model through its built-in `skill` tool—when your request semantically matches a skill's `description`, the agent can load it on its own.

---

## 3. Writing Skills & Copy-Pasteable Templates

Every `SKILL.md` consists of **YAML frontmatter** (`name` and `description`) followed by **structured Markdown instructions** (checklists, commands, rules, and output formats).

### Template 1: Generic Skill Template (`.agents/skills/<skill-name>/SKILL.md`)

```markdown
---
name: <skill-name>
description: Clear, specific summary of when the agent should load this skill and what it accomplishes
---

## Objective
State the exact goal of this workflow in 1–2 sentences.

## Prerequisites & Context
- Read `<relevant-doc-or-file>` before making changes.
- Verify any required environment state before running commands.

## Step-by-Step Checklist
1. First concrete action or inspection step.
2. Second concrete action or implementation step.
3. Run validation commands:
   - `<test-command>`
   - `<lint-or-typecheck-command>`

## Rules & Guardrails
- Do not modify unrelated files or bypass failing checks.
- Report a concise summary of what ran and any errors encountered.
```

### Template 2: Code Validation Skill (`.agents/skills/validate/SKILL.md`)

```markdown
---
name: validate
description: Run the project's full local verification pipeline (tests, formatting, linting, and static type checking) and summarize any failures
---

## Validation Checklist
Run each check in order from the project root and stop or report clearly if any step fails:

1. **Test Suite:**
   `uv run pytest -q`
2. **Code Formatting Check:**
   `uv run ruff format --check .`
3. **Linter:**
   `uv run ruff check .`
4. **Static Type Checker:**
   `uv run ty check`

## Rules
- If formatting fails, report which files need formatting (or format them if requested) and re-verify.
- Summarize pass/fail status for all four checks in a short final report.
```

### Template 3: Pull Request Workflow Skill (`.agents/skills/pull-request/SKILL.md`)

```markdown
---
name: pull-request
description: Finalize approved changes by running local checks, cleaning up commits, rebasing onto main, and opening or updating a draft pull request
---

## Checklist
1. Run local CI checks (`@validate`). If any check fails, stop and report the failure instead of opening a PR.
2. Stage and commit approved changes:
   - Squash any messy `wip` or `fixup` commits into logical commits.
3. Rebase onto `main` and resolve any conflicts cleanly.
4. Create or update a draft pull request:
   - Check whether an open PR already exists for the branch; update it if present, otherwise create a new draft PR.
   - If history was rewritten locally, push using `--force-with-lease`.
   - Format title as `[ticket-id] - [concise summary]`.
   - Write a bullet-point description and link issues with `related to #<num>` or `resolves #<num>`.

## Rules
- Never push directly to `main`.
- Never merge the pull request automatically; leave it in draft for human review.
```

---

## 4. Composable Skills (Unix Philosophy)

Just like good software functions, the best skills follow the Unix philosophy: **do one thing and do it well**.

* **Avoid monolithic "do-everything" skills** (e.g., `cracked-engineer-god-mode`) that combine unrelated steps and become rigid to reuse.
* **Break workflows into small, focused skills** that can be used independently *or* composed together:
  * `review` — Inspects uncommitted diffs for bugs, edge cases, and missing tests.
  * `validate` — Runs tests, formatter, linter, and type checker.
  * `commit` — Stages changes and writes a clean conventional commit message.
  * `publish` — Rebases onto `main`, pushes the feature branch, and drafts a PR.

### Template 4: Composing Smaller Skills Into a Higher-Level Workflow

Instead of duplicating instructions across files, create a coordinator skill that loads smaller skills in order:

```markdown
---
name: ship-feature
description: Validate changes, review diffs, and prepare a clean pull request by orchestrating smaller workflow skills
---

## Workflow Sequence
Execute the following skills in order without skipping steps:

1. Load and execute `@validate` to verify tests, formatting, linting, and types pass.
2. Load and execute `@review` to audit the working diff for edge cases or regressions.
3. If both pass with no blocking issues, load and execute `@pull-request` to commit, rebase, and draft the PR.
```

---

## 5. Controlling Skill Access via `permissions` (`opencode.jsonc`)

Because OpenCode exposes skills via the native `skill` tool, you can allow, gate, or hide specific skills globally or per agent in `opencode.jsonc`:

* `"allow"`: Skill loads immediately without prompting.
* `"ask"`: OpenCode asks your permission before loading the skill into context.
* `"deny"`: Skill is hidden from the agent and blocked from loading.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "allow" },
    { "action": "skill", "resource": "internal-*", "effect": "deny" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" }
  ],
  "agents": {
    "plan": {
      "permissions": [
        // Broad deny first, narrow exception second (last matching rule wins)
        { "action": "skill", "resource": "*", "effect": "deny" },
        { "action": "skill", "resource": "read-only-*", "effect": "allow" }
      ]
    }
  }
}
```

---

## 6. Custom Commands & Dynamic Prompts (`.opencode/commands/`)

**Custom commands** are user-triggered TUI slash shortcuts (`/command-name`) stored in:
* **Project commands:** `.opencode/commands/<name>.md`
* **Global commands:** `~/.config/opencode/commands/<name>.md`

### Skills vs. Custom Commands
* **Skills (`@skill-name` / `skill` tool):** Exposed to the LLM so the agent can discover and load them autonomously when semantically relevant, or you can invoke them with `@`.
* **Custom Commands (`/command-name`):** Manual TUI shortcuts triggered explicitly by *you*, supporting dynamic argument substitution and live shell output injection.

### Dynamic Prompt Features in Commands
1. **Argument Substitution (`$ARGUMENTS`, `$1`, `$2`, ...):**
   * `$ARGUMENTS` expands to everything typed after `/command-name`.
   * `$1`, `$2`, etc. expand to individual positional arguments.
2. **Shell Output Injection (`` !`<command>` ``):**
   * Executes the shell snippet when you run the command and injects its live stdout into the prompt before sending it to the model.
   * *(Note: `@path/to/file` autocomplete does not expand inside command files—instead, instruct the model explicitly to read the file, e.g., `Read src/auth/session.py`.)*

### Example Command 1: Parameterized Git Commit Shortcut (`.opencode/commands/commit.md`)

```markdown
---
description: Review current diff, stage changes, commit with the provided message, and rebase onto origin/main
---

Review `git status` and `git diff` to ensure no secrets or temporary files are staged.
Stage the approved changes and commit them with the message:

$ARGUMENTS

After committing, run `git pull --rebase origin main` and report the resulting commit and branch status.
```
*Usage:* `/commit Add rate limiting to login endpoint`

### Example Command 2: Dynamic Port & Listener Inspection (`.opencode/commands/dev-server.md`)

```markdown
---
description: Check active TCP listeners and start the local development server on the requested port
---

Target port (default to 8080 if empty): $ARGUMENTS

Current listening TCP sockets on this machine:
!`lsof -nP -iTCP -sTCP:LISTEN`

Check whether the application server is already running on the target port.
- If it is already running, reuse it and report its URL.
- Otherwise, start `uv run server.py <port>` in the background and verify it responds.
```
*Usage:* `/dev-server 8080`

---

## 7. Big-Picture Comparison: `AGENTS.md` vs. Skills vs. Custom Tools vs. Agents

Choosing the right abstraction keeps your setup clean, token-efficient, and easy to maintain:

| Dimension | `AGENTS.md` | Skills (`SKILL.md`) | Custom Tools (`.opencode/plugins/*.ts`) | Custom Agents (`.opencode/agents/*.md`) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Purpose** | Always-on project rules, conventions, architecture map, and core commands. | Reusable, on-demand workflow prompts and checklists for recurring tasks. | Deterministic TypeScript code executing typed actions and returning structured output. | Specialized AI personas with custom prompts, models, `steps` limits, and permissions. |
| **When Loaded** | Automatically at the start of **every** session (nested files load when entering subdirs). | Loaded **on demand** when invoked via `@skill`, `/skills`, or the model's `skill` tool. | Advertised in tool schemas; executed whenever the model emits a tool call. | Selected as primary mode (`Shift+Tab`) or spawned in an isolated child session (subagent). |
| **Token Footprint** | Paid on every single turn in the session. | Zero prompt overhead until triggered. | Schema overhead only; heavy logic runs in code outside the LLM. | Isolated child context (for subagents) or dedicated primary session. |
| **Best Example** | *"Use `uv run pytest`; never use `any`; leave changes unstaged."* | *"Run our 4-step `@validate` check or draft a `@pull-request`."* | *`run_slop` tool running an interpreter via `spawnSync` and returning JSON.* | *Read-only `audit-auth` subagent with `edit`/`shell` denied and `steps: 8`.* |

### Quick Decision Rule
* **Need the model to know a rule in every session?** -> Put it in **`AGENTS.md`**.
* **Need a repeatable multi-step prompt workflow you run occasionally?** -> Make a **Skill** (or a **Custom Command** if you want `/slash` arguments and `` !`shell` `` injection).
* **Need deterministic code execution with typed inputs/outputs?** -> Build a **Custom Tool**.
* **Need isolated context, a different model/thinking budget, or strict tool/permission boundaries?** -> Create a **Custom Agent / Subagent**.
