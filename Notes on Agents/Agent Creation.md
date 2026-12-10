# OpenCode Agents: Architecture, Templates & Real-World Engineering Guide

## 1. What "Agents" Mean in OpenCode

In OpenCode, the word **agent** operates at two levels:

1. **The Coding Agent Harness (`opencode`):** The runtime environment that connects an LLM to your workspace, files, shell, and tools.
2. **Configurable Agent Profiles:** Specialized AI personas inside OpenCode, each bundled with its own:
   * **System prompt** (instructions, coding standards, or review rubrics)
   * **Model & thinking variant** (e.g., high-reasoning frontier model vs. fast, low-cost search model)
   * **Execution mode** (`primary`, `subagent`, or `all`)
   * **Tool & subagent permissions** (fine-grained `allow`, `ask`, and `deny` rules)
   * **Iteration limits** (`steps` cap per turn)

### Built-In OpenCode Agents

OpenCode includes four visible built-in agents out of the box:

| Agent ID | Mode | Purpose & Default Behavior |
| :--- | :--- | :--- |
| `build` | `primary` | Default coding agent. Full file editing, shell execution, and workspace access (`.env` reads ask approval). |
| `plan` | `primary` | Investigates codebases, runs read/discovery checks, and drafts implementation plans without modifying project files. |
| `general` | `subagent` | Multi-step research and execution worker with broad tool access, but cannot spawn nested subagents. |
| `explore` | `subagent` | Fast, read-only codebase and web explorer for mapping files, symbols, and documentation without making edits. |

*(Note: OpenCode also runs internal hidden maintenance agents for compaction, session titles, and summaries that cannot be invoked directly.)*

---

## 2. Where Agent Definitions Live & How They Merge

You can define agents in **Markdown files** (recommended for rich system prompts) or directly inside **`opencode.jsonc`**.

### File Locations
* **Project-scoped agents:** `.opencode/agents/<name>.md` (shared with your team via Git)
* **Global personal agents:** `~/.config/opencode/agents/<name>.md` (available across all repositories on your machine)

### Agent ID Resolution
* By default, the filename (or relative subpath) becomes the agent's ID:
  * `.opencode/agents/reviewer.md` -> `reviewer`
  * `.opencode/agents/security/auth-auditor.md` -> `security/auth-auditor`
* You can override the path-derived ID by adding an explicit `name:` field in the YAML frontmatter.
* OpenCode watches `.opencode/agents/` and `opencode.jsonc` and hot-reloads changes automatically (or you can trigger `/reload` in the TUI).

### Configuration Precedence & Merging
* Global config (`~/.config/opencode/opencode.jsonc`) loads first, followed by project config (`opencode.jsonc`) and `.opencode/agents/*.md`.
* Scalar settings (`model`, `steps`, `mode`, `description`) override earlier values, while `permissions` rules **append in order**—so global safety rules run first and agent-specific rules refine them.

---

## 3. Model Parameters & Temperature Tuning

Prompt instructions shape *what* an agent aims to do, while provider request parameters like **temperature** shape *how deterministic or exploratory* token sampling is.

### How Temperature Works
* **Low (`0.0 – 0.2`):** Deterministic, focused, repeatable outputs. Best for code review, migrations, structured parsing, and bug fixes.
* **Medium (`0.3 – 0.5`):** Balanced variety and precision.
* **High (`0.7 – 1.0`):** Higher lexical diversity and brainstorming breadth, at the cost of predictability.

### Best Practices for Temperature in Coding Agents
1. **Stick to defaults for daily coding:** Over-tuning temperature is fragile across model updates and rarely fixes a vague prompt.
2. **Reasoning models often ignore temperature:** Many reasoning/thinking models enforce fixed sampling parameters when thinking is active. If you specifically need temperature control on a model that supports disabling reasoning (such as DeepSeek V4.1 Flash Free), configure it under `providers.<provider>.models.<model>.body` in `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "opencode": {
      "models": {
        "deepseek-v4.1-flash-free": {
          "body": {
            "reasoning_effort": "none",
            "temperature": 0.1
          }
        }
      }
    }
  }
}
```

---

## 4. Complete Templates for Creating Custom Agents

### Template A: Markdown Agent File (`.opencode/agents/<agent-id>.md`)

Use YAML frontmatter for configuration and the Markdown body for the agent's system prompt.

```markdown
---
description: Concise job description shown to the primary agent and user selector
mode: subagent # primary | subagent | all
model: anthropic/claude-sonnet-5-5#high # Optional: inherits parent model if omitted
steps: 8 # Optional: max model steps before forced text summary
color: "#3b82f6" # Optional: 6-digit hex color in the TUI
hidden: false # Optional: true hides from @ autocomplete while keeping programmatic subagent access
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "**"
    effect: allow
  - action: glob
    resource: "**"
    effect: allow
  - action: grep
    resource: "**"
    effect: allow
---
# Role
You are a specialized [Domain] agent.

# Objectives
1. Inspect the relevant files and trace execution paths before making claims.
2. Report concrete findings with `file:line` references.

# Constraints
- Never modify project files or run state-changing commands.
- Separate confirmed issues from speculative suggestions.
```

### Template B: JSONC Agent Configuration (`opencode.jsonc`)

Use `opencode.jsonc` when you want all agent definitions centralized in config, need to override a built-in agent (`build`, `plan`, `explore`, `general`), or want to enforce orchestrator subagent policies.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "build",
  "agents": {
    "build": {
      "permissions": [
        { "action": "shell", "resource": "git push *", "effect": "ask" }
      ]
    },
    "quick-auditor": {
      "description": "Fast read-only security and regression auditor with strict step budget",
      "mode": "subagent",
      "model": {
        "providerID": "anthropic",
        "model": "claude-sonnet-5-5",
        "variant": "high"
      },
      "steps": 6,
      "system": "Audit the target files for security flaws, auth bypasses, and missing edge-case tests. Cite exact file paths and line numbers.",
      "permissions": [
        { "action": "*", "resource": "*", "effect": "deny" },
        { "action": "read", "resource": "src/**", "effect": "allow" },
        { "action": "read", "resource": "tests/**", "effect": "allow" },
        { "action": "grep", "resource": "*", "effect": "allow" },
        { "action": "glob", "resource": "*", "effect": "allow" }
      ]
    }
  }
}
```

### Supported V2 Agent Fields Reference

| Field | Valid Values / Type | Purpose |
| :--- | :--- | :--- |
| `description` | `string` | Explains when OpenCode or a parent model should select this agent. |
| `mode` | `"primary" \| "subagent" \| "all"` | Controls whether it runs as the main session (`primary`), child task (`subagent`), or both (`all`). Defaults to `primary`. |
| `model` | `"provider/model#variant"` or object | Pins a specific model and thinking variant; subagents inherit parent model if omitted. |
| `system` | `string` (JSONC only) | Replaces the base provider prompt (Markdown agents use the document body instead). |
| `permissions` | Array of `{ action, resource, effect }` | Ordered tool/subagent access rules (`allow`, `ask`, `deny`). Last match wins. |
| `steps` | Positive integer | Caps model turns per invocation; forces a final text summary on the last step. |
| `color` | Hex string (`"#RRGGBB"`) | Sets the badge color in the UI. |
| `hidden` | `boolean` | Hides the agent from interactive menus and `@` autocomplete. |
| `disabled` | `boolean` | Disables a built-in or inherited agent at that config layer. |

*(Avoid legacy V1 top-level keys like `temperature`, `top_p`, `prompt`, `permission`, `tools`, `disable`, or `maxSteps` in V2 agent configs.)*

---

## 5. Controlling Iteration Depth with `steps` (Detailed Mechanics & Usage Guide)

When an agent works on a task, it operates in an **agentic loop**: think -> call tools -> inspect results -> repeat until done. Without a boundary, an agent can burn tokens and time chasing dead ends or over-reading files. The `steps` option gives you a hard execution budget per prompt or subagent invocation.

### How a "Step" Is Counted Internally
* **1 step = 1 LLM inference turn** (one model response).
* **Parallel tool calls inside a single response still count as 1 step:** If the model requests `read(fileA)`, `read(fileB)`, and `grep("verifyToken")` simultaneously in one turn, OpenCode executes all three and counts that entire round-trip as **1 step**.
* **Sequential tool calls consume 1 step per round-trip:** If the model reads `fileA` first, waits for the result, and then reads `fileB` in the next turn, that consumes **2 steps**.

### Exact Lifecycle of `steps: N`
Suppose you configure `steps: 4` on an agent:
1. **Step 1:** Model analyzes your prompt and runs initial discovery tool calls (`glob`, `grep`, `read`).
2. **Step 2:** Model reads specific implementation files or runs a targeted check based on Step 1's output.
3. **Step 3:** Model performs final verification or deeper inspection.
4. **Step 4 (The Final Step):** OpenCode **automatically strips/disables all tool definitions** for this turn and injects a system directive instructing the model to **stop calling tools and summarize its findings/progress in plain text**.
5. **Resetting the Counter:** The `steps` allowance applies to a single user turn (or a single subagent invocation). As soon as you send a **new follow-up prompt** in the chat, the step counter resets back to `0` and the agent gets another `N` steps.

### How to Configure `steps` (Both Formats)

#### Option 1: In a Markdown Agent File (`.opencode/agents/<name>.md`)
Add `steps` as a positive integer in the YAML frontmatter:

```markdown
---
description: Fast code reviewer capped at 5 model turns per review
mode: primary
steps: 5
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---
You are a focused code reviewer. Batch your file reads in parallel so you finish within your step budget, then report findings in severity order.
```

#### Option 2: In `opencode.jsonc` (Custom or Built-In Agents)
Add `"steps"` inside any agent entry under `"agents"`—including overriding built-in agents like `explore` or `build`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "quick-thinker": {
      "description": "Fast reasoning with limited iterations",
      "system": "Solve problems with minimal steps. Batch independent reads together.",
      "steps": 5
    },
    "explore": {
      "steps": 6
    }
  }
}
```

### Step-by-Step: How to Use `steps` Effectively in Practice
1. **Pair `steps` with parallel tool-use instructions:** Because parallel tool calls in a single turn only cost 1 step, explicitly instruct step-capped agents in their system prompt to *"batch independent `read` and `grep` calls in parallel rather than reading one file per turn."*
2. **Choose the right step budget for the job:**
   * **`steps: 1`:** Pure text transformation or single-shot Q&A with zero tool calls allowed (since step 1 is already the final step, tools are disabled immediately).
   * **`steps: 3 – 5`:** Quick triage, targeted file lookups, or fast PR/diff sanity checks.
   * **`steps: 6 – 10`:** Focused subagent audits (`audit-auth`, `audit-billing`) or bounded `explore` searches across a subsystem.
   * **Unset (default):** Interactive `build` sessions where you are actively iterating on multi-file features, running tests, and fixing compiler/linter errors.
3. **Use `steps` in headless CI/CD pipelines (`opencode run`):** When running OpenCode non-interactively in scripts or GitHub Actions, setting `steps` on the target agent guarantees it cannot enter an infinite retry loop if a test keeps failing.
4. **Recovering if an agent hits its step cap early:** If an agent summarizes at step `N` before finishing everything, you don't lose its work—simply reply with *"Continue inspecting `src/auth/oauth.ts` and finish the summary"* to grant it a fresh `N`-step budget with full conversation history intact.

---

## 6. Subagents: Isolation, Parallelism & Cost Control

Subagents run in **isolated child sessions** spawned by a primary agent (or invoked explicitly by you).

### Why Subagents Matter in Production Workflows
1. **Context hygiene:** Raw `grep` hits, failed search attempts, and large file reads stay inside the child session. Only the concise final report returns to the parent context.
2. **Parallel execution:** Subagents run concurrently in child sessions, allowing a primary agent to dispatch multiple independent investigations simultaneously and collect their reports as each finishes.
3. **Model tiering (cost optimization):** Pair an inexpensive, fast model (e.g., `opencode/deepseek-v4.1-flash-free` or `google/gemini-3.8-flash`) on `explore` or `docs-writer` subagents while keeping a frontier reasoning model on your primary `build` agent.
4. **Principle of least privilege:** A parent coding agent can retain write/shell permissions while delegating inspection to a strictly read-only subagent.

### Two Ways to Invoke a Subagent
1. **Autonomous delegation:** Ask your primary agent naturally—OpenCode matches your request against subagent `description` fields:
   > *"Use the `explore` subagent to map all JWT middleware and session refresh endpoints, then summarize how token revocation works."*
2. **Direct `@` invocation:** Mention the subagent explicitly in the prompt box:
   > *`@explore find every webhook handler that updates subscription status`*

---

## 7. Governing Delegation with `subagent` Permissions

You can restrict which child agents a primary agent or orchestrator is allowed to spawn automatically using `action: "subagent"` rules in `permissions`.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "release-orchestrator": {
      "mode": "primary",
      "description": "Coordinates release checks using approved specialist subagents only",
      "permissions": [
        { "action": "subagent", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "audit-*", "effect": "allow" },
        { "action": "subagent", "resource": "migration-checker", "effect": "ask" }
      ]
    }
  }
}
```

### How Evaluation Works
* Rules evaluate top-to-bottom; **the last matching rule wins**.
* Put broad deny/ask rules (`"resource": "*"`) first, followed by specific allow/ask exceptions (`"resource": "audit-*"`).
* These rules govern **automatic agent-to-agent delegation**. You can still manually invoke any visible subagent directly in the UI with `@<agent-name>`.

---

## 8. Real-World Use Cases & End-to-End Agent Builds

### Use Case 1: Website Authentication Security Reviewer (`audit-auth`)
**Problem:** Changes to login, OAuth callbacks, password reset, or JWT/session middleware carry high security risk, and mixing security auditing into the main coding thread bloats context.

**Solution:** Create `.opencode/agents/audit-auth.md` as a read-only subagent with a step cap and strict path permissions:

```markdown
---
description: Audits authentication, session cookies, JWT verification, and RBAC guards for vulnerabilities
mode: subagent
model: anthropic/claude-sonnet-5-5#high
steps: 8
color: "#ef4444"
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "src/auth/**"
    effect: allow
  - action: read
    resource: "src/middleware/**"
    effect: allow
  - action: read
    resource: "tests/auth/**"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
---
You are an application security auditor specializing in web authentication.

Inspect the targeted authentication changes and check for:
1. Missing token signature, issuer, audience, or expiration validation.
2. Insecure session cookie flags (`HttpOnly`, `Secure`, `SameSite`).
3. Open redirects in OAuth/login callback URLs.
4. Broken object-level or role-based authorization checks on protected routes.
5. Secrets or tokens logged in plaintext.

Output Format:
- Group findings by **Critical**, **High**, **Medium**, and **Low**.
- Cite exact `file:line` locations and explain the exploit scenario + minimal fix.
- If no issues are found, list the exact files and invariants verified.
```

**How to use it in workflow:**
After implementing an OAuth callback in `build` mode, run:
> *"Have `audit-auth` review my uncommitted changes in `src/auth/` before I commit."*

---

### Use Case 2: Subscription & Billing Webhook Verifier (`audit-billing`)
**Problem:** Subscription SaaS backends rely on idempotent payment webhooks, grace-period state transitions, and entitlement checks. A subtle bug can grant free paid access or double-charge customers.

**Solution:** Define a specialized subagent in `.opencode/agents/audit-billing.md` that can read billing code and run read-only test suites, without modifying code or touching `.env` secrets:

```markdown
---
description: Verifies subscription state machines, webhook signature checks, and idempotency handling
mode: subagent
steps: 10
color: "#10b981"
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "src/billing/**"
    effect: allow
  - action: read
    resource: "src/webhooks/**"
    effect: allow
  - action: read
    resource: "tests/billing/**"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
  - action: shell
    resource: "uv run pytest tests/billing/*"
    effect: allow
---
You are a subscription billing systems specialist.

Verify the subscription lifecycle and webhook handlers against these invariants:
1. **Signature verification:** Raw request body is verified against the provider signature before parsing JSON.
2. **Idempotency:** Duplicate webhook `event_id` deliveries are safely ignored without duplicate state transitions.
3. **Out-of-order events:** Late `invoice.paid` or `customer.subscription.updated` events cannot overwrite a newer cancellation or plan downgrade.
4. **Entitlement sync:** Plan tier and `current_period_end` match database records.

Run `uv run pytest tests/billing/*` to verify existing tests pass, then report any missing edge-case tests or race conditions with `file:line` evidence.
```

---

### Use Case 3: Multi-Agent Feature Pipeline (Primary Orchestrator + Parallel Subagents)
**Problem:** Building a full-stack feature (e.g., adding a "Team Seat Management" tier to a SaaS app) requires exploring existing schemas, implementing backend/frontend changes, and auditing permissions—all without exhausting a single context window.

**Workflow Architecture:**
1. **Discovery (`explore` subagent on a cheap/fast model):** Maps existing subscription models, middleware, and UI components in parallel child sessions.
2. **Planning (`plan` primary agent):** Reviews the subagent summaries and writes a scoped implementation checklist.
3. **Implementation (`build` primary agent on a strong coding model):** Implements the database migration, API endpoints, and tests incrementally.
4. **Verification (`audit-auth` + `audit-billing` subagents in parallel):** Both specialized reviewers inspect the diff concurrently in isolated child contexts and report findings back to `build` for final fixes.
